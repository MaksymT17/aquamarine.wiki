> Welcome to the aquamarine wiki!


# Basic information

Current library able to make comparison of images. Based on 2 pictures made in the same position and similar conditions. Library will take data of pixels via reading file as matrix of RGB values and provide difference results. 
This results are representation of pixels changes, and if this changed pixels are connected there is a chance that this changes are related to the one object. 

Part of this changes can be skipped to avoid [image 'noise'](https://en.wikipedia.org/wiki/Image_noise), which happens 
normally if lighting conditions changed(for example sun is shinning with different brightness level, and objects under this light also can change color, but these are the same objects). As result this library should take care about 
avoiding of results with such color changes which related to not changed objects. For resolving this, added set of parameters which user are able to change and comparison will be adjusted. For example 'affinity threshold' - to 
make definitions what is a color change, when user can define what maximum level of changed color is a noise, and otherwise - bigger value means potential object. 'Minimum pixels in object' - defines how many pixels should be connect to determine that its object, if less - in output results  such change will be ignored in results

Movement its also kind of object changes, but with some pattern, and this pattern should be checked on some collection of images. For example if positions of changed objects found, in next checks for 3 images this change will 
be present with direction pattern(left, right etc.). By this way can be confirmed if movement found or not.

# Algorithms

For searching objects was selected Breadth-first search algorithm, where for every potential pixels change will be checked all neighbor pixels and new found changes will be passed in next iteration, algorithm will be finished if 
all neighbor pixels will be checked, and no more changes found. Resulting of this will array(std::vector) of pixels. To make such search optimized were added few optimizations: 1) multi-threading for [BFS-search](https://en.wikipedia.org/wiki/Breadth-first_search), 2) user defined 'step' for checking pixels.

### Multi-threaded BFS:
Firstly will be selected optimal count of threads available, because every type of CPUs supports different count of threads. And implementation will select some appropriate number to execute calculation fast and at the same time few threads should be available for maintaining process and services launched under operation system. Rough percent of maximum load of CPU is near to 70%. If target CPU will support only 1 thread, then, no way - will be used this one thread. Considering this points - better to use CPU for this library with multi-threading support because its really make impact on calculation time.

_On image below shown example for start positions for check for first and second threads, in case if optimal threads count will be equal 2:_

![dfxfd](https://github.com/MaksymT17/aquamarine/blob/master/inputs/wiki_threaded_bfs.jpg)
### Pixel step:
Means that user can define how frequently checks on the image have to be done, to check with interval. Especially in high resolution pictures there is no need to check every pixel, because in generally the result of such search will be the same. But checks without step will be slower. Only one requirement: step should be able  to detect smallest objects.
