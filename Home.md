> Welcome to the aquamarine wiki!


# Basic information

Current software able to make comparison of images. Based on 2 pictures made in the same position and similar conditions. Library will take data of pixels via reading file as matrix of RGB values and provide difference results. 
This results are representation of pixels changes, and if this changed pixels are connected - there is a chance that this changes are related to the one object. 

Part of this changes can be skipped to avoid [image 'noise'](https://en.wikipedia.org/wiki/Image_noise), which happens 
normally if lighting conditions changed(for example sun is shinning with different brightness level, and objects under this light also can change color, but these are the same objects). Taking it into account, this software should take care about ignoring of pixels with such color changes which related to not changed or moved objects. For resolving this, added set of parameters which user able to change and comparison will be adjusted regarding to particular circumstances. For example, parameter '_affinity threshold_' - to make definition about what is a color change, when user can set value of maximum level of changed color which have to recognized as a noise.In simple words, this is kind of sensitivity value for color change, if value will be bigger then this defined constant for every checked pixel - it will mean that pixel change found. Depending on processing type such change will be recognized for example - as possible part of object.  '_Minimum pixels in object_' - defines how many pixels should be connected to each other to determine that its object, if less - in output results such object will be skipped. This parameter use provides skipping of unnecessary changes, which normally happens in outdoor natural conditions. In some cases there is no needs to track if grass or tree leafs are trembling under wind impact, much more important will be to focus on bigger objects.

Movement it is also kind of object changes, but with some pattern, and this pattern should be checked on some collection of images. For example, if positions of changed objects found, in next checks for 3 images this change will be present with direction pattern(left, right etc.). By this approach can be confirmed if movement found or not. For optimization purposes class implemented for movement detection checking only area of previously found objects and tracking how they behaving during period of time.


# Algorithms

For searching objects was selected Breadth-first search algorithm, where for every potential pixels change will be checked all neighbor pixels and new found changes will be passed in next iteration, algorithm will be finished if 
all neighbor pixels will be checked, and no more changes found. Resulting of this will array(std::vector) of pixels. To make such search optimized were added few optimizations: 1) multi-threading for [BFS-search](https://en.wikipedia.org/wiki/Breadth-first_search), 2) user defined 'step' for checking pixels.

### Multi-threaded BFS:
Firstly will be selected optimal count of threads available, because every type of CPUs supports different count of threads. And implementation will select some appropriate number to execute calculation fast and at the same time few threads should be available for maintaining process and services launched under operation system. Rough percent of maximum load of CPU is near to 70%. If target CPU will support only 1 thread, then, no way - will be used this one thread. Considering this points - better to use CPU for this library with multi-threading support because its really make impact on calculation time.

_On image below shown example for start positions for check for first and second threads, in case if optimal threads count will be equal 2:_

![dfxfd](https://github.com/MaksymT17/aquamarine/blob/master/inputs/wiki_threaded_bfs.jpg)
### Pixel step:
Means that user can define how frequently checks on the image have to be done, to check with interval. Especially in high resolution pictures there is no need to check every pixel, because in generally the result of such search will be the same. But checks without step will be slower. Only one requirement: step should be able  to detect smallest objects.
