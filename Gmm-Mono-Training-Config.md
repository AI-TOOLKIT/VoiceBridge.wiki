# Gmm Mono Model Training Configuration Options (train.conf)
This configuration file is passed to the TrainGmmMono() function in VoiceBridge. All possible parameters in this configuration file together with their default values are documented hereunder. In most of the cases the default values will be ok and you will not need to use and change these parameters.

**scale-opts** : Scale options for gmm-align-compiled.

	type: string, default: --transition-scale=1.0 --acoustic-scale=0.1 --self-loop-scale=0.1,
    usage example: --scale-opts=--transition-scale=1.0 --acoustic-scale=0.1 --self-loop-scale=0.1

NOTE: The scale-opts parameter contains 3 other parameters. Take a look at the usage example and:
1. Notice that there is no space between the equal signs and the properties!
2. Notice that after the first equal sign there is no " or ' and that the properties are listed with a space between them on one line without a line break!

**num-iters** : Number of iterations of training.

	type: int, default: 40, usage example: --num-iters=40

**max-iter-inc** : Last iteration to increase #Gauss on.

	type: int, default: 30, usage example: --max-iter-inc=30

**totgauss** : Target #Gaussians.

	type: int, default: 1000, usage example: --totgauss=1000

**boost-silence** : Factor by which to boost silence likelihoods in alignment.

	type: double, default: 1.0, usage example: --boost-silence=1.0

**realign-iters** : Realign data in these iteration steps.

	type: string, default: 1 2 3 4 5 6 7 8 9 10 12 14 16 18 20 23 26 29 32 35 38
    usage example: --realign-iters=1 2 3 4 5 6 7 8 9 10 12 14 16 18 20 23 26 29 32 35 38

**stage** : Start from this stage. Can be used to skip some of the steps which have been done already before.

	type: int, default: -4, usage example: --stage=-4

NOTE: The stage parameter is a value <= 0. This parameter should not be used in production ready systems but only in testing phase. Make sure that you remove this parameter from the config file after you do not need it! This parameter can also be set in the source code.

**power** : Exponent to determine number of gaussians from occurrence counts.

	type: double, default: 0.25, usage example: --power=0.25

**careful** : If true, do 'careful' alignment, which is better at detecting alignment failure (involves loop to start of decoding graph).

	type: bool, default: false, usage example: --careful=false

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
