# TRACE Sight

**비상업 연구 미리보기, 재배포 금지**

EIXORN's lighting analysis model for TRACE on Apple Silicon. The [r23 release](https://github.com/yunseonglab-droid/trace-sight-models/releases/tag/trace-sight-r23-cc53cd55661a) contains 20 quantized weight files. TRACE checks their sizes and SHA-256 digests against the catalog bundled in the app. This repository does not ship the training photographs or the application.

## License and use

No open-source or open-weight license is granted here. The release is provided for use with the TRACE preview, subject to applicable rights and permissions. This notice grants no rights to redistribute the weights, publish derived models or use them commercially. Public availability does not establish that those rights have been cleared. Contact EIXORN before any additional use. No license to the source photographs is conveyed.

**Rights review is ongoing.** We have not verified permission for all training inputs to support public distribution of trained weights or commercial use. We have not identified an express permission for those uses in the research notices linked below. These notices concern the original material. Their application to specific trained weights remains unresolved. Rights holders can [open an issue](https://github.com/yunseonglab-droid/trace-sight-models/issues) identifying a source for review without posting private photos.

## Research sources and limits

- [Yale Face Database B](https://cvc.cs.yale.edu/cvc/projects/yalefacesB/yalefacesB.html) and [Extended Yale Face Database B](https://vision.ucsd.edu/datasets/extended-yale-face-database-b-b) were used in the broader research program. Yale's notice describes research use, attribution and restrictions on including its images in publicly distributed databases. The [archived extended database notice](https://raw.githubusercontent.com/CharlesLiangZHY/PhotometricStereo/master/CroppedYale/ExtYaleB.html) describes research use and requests citations. R23 excluded 2,414 overlapping Yale B images from its new training batch. That does not establish exclusion from all earlier stages.
- [USC ICT Light Stage facial reflectance data](https://vgl.ict.usc.edu/Research/FaceDemo/) informed simulated lighting combinations considered in R23. Those combinations are distinct from photographs of actual lighting setups. The demo's download links do not document a general commercial license for derived weights.
- Public photography tutorials, including [Digital Photography School](https://digital-photography-school.com/great-portraits-one-light/), supplied examples for training and evaluation. Labels inferred from captions may be inaccurate. Availability on the web alone does not document reuse rights.

### Acknowledgments

A. S. Georghiades, P. N. Belhumeur and D. J. Kriegman, *From Few to Many: Illumination Cone Models for Face Recognition Under Variable Lighting and Pose*, IEEE TPAMI, 2001.

K.-C. Lee, J. Ho and D. J. Kriegman, *Acquiring Linear Subspaces for Face Recognition Under Variable Lighting*, IEEE TPAMI, 2005.

P. Debevec, T. Hawkins, C. Tchou, H.-P. Duiker, W. Sarokin and M. Sagar, *Acquiring the Reflectance Field of a Human Face*, SIGGRAPH, 2000.

## 한국어 안내

TRACE 미리보기용 가중치입니다. 오픈소스나 자유 재배포 라이선스를 부여하지 않습니다. 학습 자료 전체에 대해 가중치 공개와 상업적 사용 권한이 확인되지 않았습니다. 제3자 재배포·파생 모델 공개·상업 이용은 별도 권리 확인이 필요합니다. 사진 원본에 대한 권한을 제공하지 않습니다. 모델의 광원 추정은 실제 점등 기록과 다를 수 있습니다.
