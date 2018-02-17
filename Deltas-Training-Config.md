# Delta + delta-delta triphone model Training Configuration Options (tri1.conf)
This configuration file is passed to the TrainDeltas() function in VoiceBridge. All possible parameters in this configuration file together with their default values are documented hereunder. In most of the cases the default values will be ok and you will not need to use and change these parameters.

**scale-opts** : Scale options for gmm-align-compiled.

	type: string, default: --transition-scale=1.0 --acoustic-scale=0.1 --self-loop-scale=0.1,
    usage example: --scale-opts=--transition-scale=1.0 --acoustic-scale=0.1 --self-loop-scale=0.1

NOTE: The scale-opts parameter contains 3 other parameters. Take a look at the usage example and:
1. Notice that there is no space between the equal signs and the properties!
2. Notice that after the first equal sign there is no " or ' and that the properties are listed with a space between them on one line without a line break!

**delta-opts** : Can be used to add extra options to add deltas.

	type: string, default: see below,
    usage example: --delta-opts=--delta-order=2 --delta-window=2

Possible options:

	--truncate, If nonzero, first truncate features to this dimension,  type: int, default: 0
	--delta-order, Order of delta computation, type: int, default: 2
    --delta-window, Parameter controlling window for delta computation (actual window size for each delta order is 1 + 2*delta-window-size), type: int, default: 2

NOTE: The delta-opts parameter may contain several other parameters. Take a look at the usage example and:
1. Notice that there is no space between the equal signs and the properties!
2. Notice that after the first equal sign there is no " or ' and that the properties are listed with a space between them on one line without a line break!

**context-opts** : Accumulate statistics for phonetic-context tree building options (AccTreeStats). E.g. use '\--context-width=5 \--central-position=2' for quinphone.

	type: string, default: see below,
    usage example: --context-opts=--context-width=5 --central-position=2

Possible options:

	--var-floor, Variance floor for tree clustering, type: BaseFloat, default: 0.01
	--context-width, Context window size, type: int, default: 3
	--central-position, Central context-window position (zero-based), type: int, default: 1

NOTE: The context-opts parameter may contain several other parameters. Take a look at the usage example and:
1. Notice that there is no space between the equal signs and the properties!
2. Notice that after the first equal sign there is no " or ' and that the properties are listed with a space between them on one line without a line break!

**num-iters** : Number of iterations of training.

	type: int, default: 35, usage example: --num-iters=35

**max-iter-inc** : Last iteration to increase #Gauss on.

	type: int, default: 25, usage example: --max-iter-inc=25

**totgauss** : Target #Gaussians.

	type: int, default: 10000, usage example: --totgauss=10000

**boost-silence** : Factor by which to boost silence likelihoods in alignment.

	type: double, default: 1.0, usage example: --boost-silence=1.0

**realign-iters** : Realign data in these iteration steps.

	type: string, default: 10 20 30, usage example: --realign-iters=10 20 30

**stage** : Start from this stage. Can be used to skip some of the steps which have been done already before.

	type: int, default: -4, usage example: --stage=-4

NOTE: The stage parameter is a value <= 0. This parameter should not be used in production ready systems but only in testing phase. Make sure that you remove this parameter from the config file after you do not need it! This parameter can also be set in the source code.

**power** : Exponent to determine number of gaussians from occurrence counts.

	type: double, default: 0.25, usage example: --power=0.25

**beam** : Decoding beam used in alignment.

	type: int, default: 10, usage example: --beam=10

**retry-beam** : Decoding beam for second try at alignment.

	type: int, default: 40, usage example: --retry-beam=40

**careful** : If true, do 'careful' alignment, which is better at detecting alignment failure (involves loop to start of decoding graph).

	type: bool, default: false, usage example: --careful=false

**cluster-thresh** : For build-tree control final bottom-up clustering of leaves.

	type: int, default: -1, usage example: --cluster-thresh=-1

**cmvn-opts** : Can be used to add extra options to the application of cepstral mean and (optionally) variance normalization (cmvn).

	type: string, default: see below, usage example: --cmvn-opts=--norm-vars=true --reverse=true

NOTE: The cmvn-opts parameter may contain several other parameters.
1. Notice that there is no space between the equal signs and the properties!
2. Notice that after the first equal sign there is no " or ' and that the properties are listed with a space between them on one line without a line break!

The following cmvn parameters are available:

    --norm-vars : If true, normalize variances.
    type: bool, default: false, usage example: --norm-vars=false

    --norm-means : You can set this to false to turn off mean normalization. Note, the same can be achieved by using 'fake' CMVN stats; see the --fake option to ComputeCmvnStats().
    type: bool, default: true, usage example: --norm-means=true

	--skip-dims : Dimensions for which to skip normalization: colon-separated list of integers, e.g. 13:14:15
    type: string, default: , usage example: --skip-dims=13:14:15

    --reverse : If true, apply CMVN in a reverse sense, so as to transform zero-mean, unit-variance input into data with the given mean and variance.
    type: bool, default: false, usage example: --reverse=false


> NOTE: this information is based on Kaldi (http://kaldi-asr.org).


You may also visit the VoiceBridge official website for more info: [VoiceBridge website.](https://ai-toolkit.blogspot.com/p/voicebridge.html)
