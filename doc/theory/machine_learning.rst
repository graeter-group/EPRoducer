.. _machine-learning:

=======================================
Beyond the candidates: machine learning
=======================================

EPRoducer explains a spectrum only as well as its candidate radicals allow.
Because a radical that the candidate set lacks cannot appear in the fit (see
:ref:`epr-lincomb`), and every candidate costs a DFT optimization and a
:math:`g`-tensor calculation, the reconstruction of a spectrum depends on how
well we anticipate its chemistry. We therefore propose a learning approach that
derives the candidates from the spectrum itself and aims to explain any EPR
spectrum.

.. note::

    The models of this page are not part of EPRoducer. They are under
    development, and this page describes the approach and how it connects to
    EPRoducer.

.. figure:: figures/learning_radicals_scheme.png
    :width: 100%
    :align: center

    Learning radicals from EPR spectra. Orange blocks are machine learning
    models, blue blocks require quantum-chemical calculations, green blocks
    show the outcome, and grey blocks hold data. SplitGval splits the measured
    spectrum into effective :math:`g` tensors :math:`\mathbf{g}_i`, one per
    radical species. For each :math:`\mathbf{g}_i`, FlowEPRMol samples
    candidate radicals :math:`G \sim p(G \mid \mathbf{g}_i)`, and GNN-values
    predicts the :math:`g` tensor :math:`\hat{\mathbf{g}}` of every candidate
    and keeps those with :math:`\hat{\mathbf{g}} \approx \mathbf{g}_i`.
    EPRoducer computes the :math:`g` tensors of the selected candidates with
    DFT and fits the measured spectrum with their simulated spectra, which
    yields the assigned radicals, their proportions :math:`p_k` and the fitted
    spectrum. Both models learn from a dataset of radicals with DFT :math:`g`
    tensors, and GNN-values also guides the training of FlowEPRMol (dashed
    arrows).

The approach combines three machine learning models:

* **SplitGval** splits the measured spectrum into a few effective :math:`g`
  tensors :math:`\mathbf{g}_i = (g_1, g_2, g_3)_i`, one for each radical
  species that contributes to it.
* **FlowEPRMol** takes one of these :math:`g` tensors and generates radicals
  that have it, i.e. it samples radical structures :math:`G` from the
  conditional distribution :math:`p(G \mid \mathbf{g}_i)`.
* **GNN-values** takes a radical and predicts its :math:`g` tensor
  :math:`\hat{\mathbf{g}}` without a quantum-chemical calculation, which lets
  us discard the generated candidates whose :math:`\hat{\mathbf{g}}` lies far
  from :math:`\mathbf{g}_i`.

The candidates that survive this screening enter EPRoducer, which computes
their :math:`g` tensors with DFT and fits the measured spectrum with them.

SplitGval
=========

SplitGval is the simplest part of the workflow, although it has not been built
yet. A suitable design can follow a simplified version of the representation
of Xiong *et al.*, who condition a generative model of molecules on
one-dimensional NMR spectra [Xiong2025]_. They interpolate each spectrum onto a
fixed grid, normalize it to its highest peak, cut it into tokens with two
one-dimensional convolutional layers, and process the tokens with a
transformer encoder, whose attention relates separated peaks. For SplitGval,
the grid can run over :math:`g` instead of the magnetic field, so that spectra
recorded at different microwave frequencies share one input format. The
training spectra need no measurement or DFT data, because they can come from
random combinations of parameters, random linear combinations and random
noise, which reproduce experimental samples synthetically.

GNN-values
==========

GNN-values is built on MACE, a message-passing neural network that learns
atomic properties from the three-dimensional structure of a molecule
[Batatia2022]_. MACE represents a molecule as a graph in which every atom is a
node connected to the atoms within a cutoff distance, and builds equivariant
messages of high body order at a low cost, so that two or three layers already
capture many-body correlations. Its readout uses only the invariant features.

GNN-values keeps this architecture and changes only what the readout predicts.
Instead of one site energy, every layer reads out three invariant numbers per
atom. GNN-values sums them over the layers and averages them over all atoms of
the radical, which yields three numbers :math:`(u_1, u_2, u_3)` per radical. A
monotonic parametrization turns them into the principal values,

.. math::
    :label: gnn-values-head

    \hat{g}_3 = g_0 + s\,u_3 ,
    \qquad
    \hat{g}_2 = \hat{g}_3 + s_\Delta \ln\!\left(1 + e^{u_2}\right) ,
    \qquad
    \hat{g}_1 = \hat{g}_2 + s_\Delta \ln\!\left(1 + e^{u_1}\right) ,

where three constants of the training set fix the scale: the shift
:math:`g_0 = 2.00198` (mean of the smallest principal value), the scale
:math:`s = 4.50\times10^{-3}` (standard deviation of all principal values),
and :math:`s_\Delta = 1.77\times10^{-3}` (mean gap between neighbouring
principal values). Because the softplus function :math:`\ln(1 + e^{u})` is
always positive, the prediction satisfies :math:`\hat{g}_1 \geq \hat{g}_2 \geq
\hat{g}_3` by construction. The loss is the squared error of the three
principal values in units of :math:`s`,

.. math::
    :label: gnn-values-loss

    \mathcal{L}_{\mathrm{GNN}} = \frac{1}{3} \sum_{k=1}^{3}
    \left( \frac{\hat{g}_k - g_k}{s} \right)^2 ,

averaged over the radicals of a batch, where :math:`g_k` are the DFT values.
Without the scaling, the deviations of about :math:`10^{-3}` would produce
gradients too small for the optimizer to act on. Averaging over all atoms frees
GNN-values from knowing which atom hosts the unpaired electron, a label that
the radicals generated by FlowEPRMol do not carry.

GNN-values is not trained from scratch. It starts from the foundation model
MACE-OMOL-0 [Batatia2024]_, trained on four million structures of OMol25
[Levine2026]_, which also embeds the total charge and the spin multiplicity of
the molecule. GNN-values inherits all its weights except those of the readout,
and it is fine-tuned in two stages: first with a frozen backbone, so that the
large gradients of the untrained readout cannot erase the pretrained features,
and then with all parameters and a learning rate three orders of magnitude
smaller.

Flow matching and FlowMol
=========================

Flow matching learns a time-dependent vector field that transports samples of
a simple prior distribution :math:`p_0` into samples of the data distribution
:math:`p_1` [Lipman2023]_. Given a prior sample :math:`\mathbf{x}_0` and a data
sample :math:`\mathbf{x}_1`, the linear interpolant :math:`\mathbf{x}_t =
(1-t)\,\mathbf{x}_0 + t\,\mathbf{x}_1` defines a straight path whose velocity a
neural network :math:`\mathbf{v}_\theta(\mathbf{x}_t, t)` learns by
regression,

.. math::
    :label: flow-matching

    \mathcal{L}_{\mathrm{FM}} = \mathrm{E}_{t,\,\mathbf{x}_0,\,\mathbf{x}_1}
    \left\| \mathbf{v}_\theta(\mathbf{x}_t, t) - (\mathbf{x}_1 - \mathbf{x}_0)
    \right\|^2 .

Generation then integrates :math:`\mathrm{d}\mathbf{x}/\mathrm{d}t =
\mathbf{v}_\theta(\mathbf{x}, t)` from a prior sample at :math:`t = 0` to
:math:`t = 1`.

FlowMol extends flow matching to molecules :math:`G = (\mathbf{x}, a, c, e)`,
which mix continuous atomic positions :math:`\mathbf{x}` with categorical atom
types :math:`a`, formal charges :math:`c` and bond orders :math:`e`
[Dunn2024a]_ [Dunn2024b]_ [Dunn2025]_. The positions follow the interpolant
above, while the categorical variables follow discrete flow matching, in which
a continuous-time Markov chain moves each variable out of a mask state
[Campbell2024]_. One network, built from geometric vector perceptrons
[Jing2021]_, predicts the final molecule :math:`\hat{G}_1` from the
intermediate one :math:`G_t`, and the total loss is the weighted sum of the
losses of the four modalities,

.. math::
    :label: flowmol-loss

    \mathcal{L}_{\mathrm{FlowMol}} = \sum_{m \in \{\mathbf{x}, a, c, e\}}
    \lambda_m \mathcal{L}_m .

A "no bond" category and fake atoms leave the size and the connectivity of the
generated molecule open.

FlowEPRMol
==========

FlowEPRMol turns FlowMol into a conditional generative model that samples
radicals for prescribed :math:`g` values :math:`\mathbf{g} = (g_1, g_2, g_3)`,
i.e. from :math:`p(G \mid \mathbf{g})` rather than from :math:`p(G)`. The
:math:`g` values enter the model in two ways:

* **As context.** The three principal values enter every atom as constant
  scalars, each through its own linear layer, and join the embeddings of the
  atom type, the formal charge and the time. Unlike the other variables, they
  do not follow a flow. At sampling time, every atom receives the target
  :math:`g` values.
* **As a target.** Similar to the flexibility loss with which Viliuga *et al.*
  generate protein backbones with a prescribed flexibility [Viliuga2025]_,
  GNN-values predicts the :math:`g` values of the final molecule that the
  network predicts from :math:`G_t`, and an additional loss term compares
  them with the :math:`g` values of the training radical,

  .. math::
      :label: flowepr-loss-g

      \mathcal{L}_{\mathbf{g}} = \mathrm{E}_{t,\,G_0,\,(G_1,\mathbf{g})}
      \left[ \frac{1}{3} \left\| \frac{\hat{\mathbf{g}}\big(\hat{G}_1(G_t, t,
      \mathbf{g})\big) - \mathbf{g}}{s} \right\|^2 \right] ,
      \qquad
      \mathcal{L}_{\mathrm{FlowEPRMol}} = \mathcal{L}_{\mathrm{FlowMol}}
      + \lambda_{\mathbf{g}} \mathcal{L}_{\mathbf{g}} .

GNN-values stays frozen during this training, and it is made differentiable
with respect to the atom types by replacing its one-hot encoding of the
elements with the probabilities that FlowEPRMol predicts for them. GNN-values
can also steer the sampling, by correcting the velocity of the positions with
the gradient of the deviation from the target,

.. math::
    :label: flowepr-guidance

    \mathbf{u}_{\mathrm{cond}}(G_t, t, \mathbf{g}) = \mathbf{u}_\theta(G_t, t,
    \mathbf{g}) - \gamma\, \nabla_{\mathbf{x}_t} \left\| \hat{\mathbf{g}}\big(
    \hat{G}_1(G_t, t, \mathbf{g})\big) - \mathbf{g} \right\|^2 ,

and rank its results with the standardized distance

.. math::
    :label: flowepr-score

    d(G) = \left\| \frac{\hat{\mathbf{g}}(G) - \mathbf{g}}{s} \right\| .

Only the radicals with the smallest :math:`d` proceed to the DFT calculations
and the fit of EPRoducer.
