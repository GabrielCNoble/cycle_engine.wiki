The renderer is one of the most developed and optmized parts of the engine so far. 

The Cycle engine render works based on command buffers and a gpu vertex cache. 

Command buffers contain all necessary information to draw an object in its correct position and orientation with the right material. Each command buffer is composed by a modelviewmatrix, a material index, a set of draw flags, a start offset within the gpu vertex cache and the index of said entity. For translucent objects, a index to a list of affecting lights is also present.