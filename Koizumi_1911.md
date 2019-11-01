## コンペとか
* [Open AI Caribbean Challenge: Mapping Disaster Risk from Aerial Imagery](https://www.drivendata.org/competitions/58/disaster-response-roof-type/page/142/)とかいうコンペ発見。

## 読んでない面白そうな論文(だいたいインターンのスラックでシェアされたやつ)

* [Improved Road Connectivity by Joint Learning of Orientation and Segmentation](http://openaccess.thecvf.com/content_CVPR_2019/papers/Batra_Improved_Road_Connectivity_by_Joint_Learning_of_Orientation_and_Segmentation_CVPR_2019_paper.pdf)

読んだ人の感想↓   
これ読んでみましたがすごいですね。
・道路の接続性を高めるために、セグメンテーションだけでなく道路の向きも学習することを提案
・UNetのEncDecを繰り返す構造を提案
・道路セグメンテーション結果を再帰的にrefineする別のCNNの 提案 ⇒ これは提案してなかったです。既存研究の流れでした。
・接続性を評価するための指標の提案
いろいろやっていてSpaceNet, DeepGlobeで最高精度。実装も公開されているので、一度試してみないと。 

* [Neural Turtle Graphics for Modeling City Road Layouts](https://arxiv.org/pdf/1910.02055v1.pdf)
* [End-to-End Deep Convolutional Active Contours for Image Segmentation](https://arxiv.org/pdf/1909.13359.pdf)

* [A new dense, sliding-window technique for instance segmentation](https://ai.facebook.com/blog/a-new-dense-sliding-window-technique-for-instance-segmentation/)

読んだ人の感想↓   
物体検出で、Sliding WindowのWindow表現を3次元(C, H, W)から4次元(V, U, H, W)に拡張したという研究。3次元の場合C=V x U (対象ピクセルの周辺ピクセル(V x U個)を縦に重ねる)となるが、4次元の場合は対象ピクセルを含むV x Uの「領域」を重ねる(各領域が2次元のサイズを持つため総計4次元となる)。

* [LABEL SUPER-RESOLUTION NETWORKS](https://openreview.net/pdf?id=rkxwShA9Ym)
* [GSCNN](https://github.com/nv-tlabs/GSCNN)

## dataset

* [airborn](https://csc.lsu.edu/~saikat/deepsat/)