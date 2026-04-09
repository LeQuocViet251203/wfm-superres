# wfm-superres
End-to-end pipeline for wide-field optical microscopy image enhancement. Covers patch extraction, Fourier-based PSF simulation, HR/LR pair generation via convolution and average pooling, multi-scale SSIM filtering, and a 16-block ResNet with PixelShuffle upsampling. Achieves SSIM=0.9629 (NA=0.25→0.65).
