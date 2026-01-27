After a massive progress of datasets and model coverage through {torchvision} GSOC 2025, a tipping point has been reached now with almost feature parity with the pytorch/vision counterpart.

But computer-vision deep-learning domain is not limited to pytorch/vision proposed dataset and models. Specifically, latest state-of-the-art models like YOLO family, RT-DETR, and SAM family get high visibility and are highly demanded. 

Furthermore, some features related to segmentation and object detection, like `fasterrcnn` and `convnext` are implemented in base R but rely on heavy sequential loop and suffer low performance. Porting those functions to C++ would raise those models performance to production comparable level.

Implementation of those models require, and torchvision perfromance improvement
- porting some existing R features to C++ and CUDA (like RPN proposal generation, non-maximum suppression of bounding-boxes, ...) 
- adding some key features currently available in other deep-learning vision frameworks  (like multiscale deformable attention, ..)
in the {torchvisionlib} wich host and build the torchvision C++ part. 

So the contributer should be confortable with polyglot programming languages ({torch}, pytorch, C++) and being agile to contribute and coordinating contributions to multiple R packages ({torchvision}, {torchvisionlib}, {torch}, other mlverse packages)  