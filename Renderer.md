The renderer is one of the most developed and optmized parts of the engine so far. 

The Cycle engine renderer works based on command buffers and a gpu vertex cache. 

### Command buffers: 

    typedef union
    {
	    mat4_t model_view_matrix;
	    struct
	    {
		    int un0, un1, un2, start;
		    int un3, un4, un5, vert_count;
		    int un6, un7, lights_index, entity_index;
		    int un8, un9, un10;
		    short material_index;
		    short draw_flags;
	    };		
    }command_buffer_t; (64 bytes wide)

Command buffers contain all necessary information to draw an object in its correct position and orientation with the right material. A command_buffer_t is 64 bytes wide.

 - model_view_matrix (mat4_t):
Is the modelviewmatrix necessary to draw the object in its proper place in space.

 - start (int):
Is an offset within the gpu vertex cache. It marks where OpenGL should start taking vertex attributes to draw that specific object.

 - vert_count (int):
How many vertices exists in that object. Used by glDrawArrays.

 - lights_index (short):
Field specific for translucent objects. ligths_index is an index to a array of lists. Each list contains IDs of the lights that interacts with a specific translucent object. 

 - entity_index (short):
Is the index of that object, which is defined upon creation.

 - material_index (short):
The index of the material to be used to render that object.

 - draw_flags (short):
A bit-mask with flags used to draw that object.


### Render Queues:

    typedef struct
    {
	    int queue_size;
	    int count;
	    int *entity_indexes;
	    command_buffer_t *base;
	    command_buffer_t *command_buffers;
    }render_queue; 

Command buffers are put in a queue to be processed by the renderer. This queue is filled by the scenegraph after it determines which objects are visible.

 - queue_size (int):
The alloc'd size of the queue.

 - count (int):
How many command buffers are inside this queue.

 - entity_indexes (int*):
Indexes of the objects that are inside this queue. Used for efficient data access by scenegraph_GetAffectingLights to determine which lights interact with each translucent objects.

 - base (command_buffer_t *):
Base address for the queue.

 - command_buffers (command_buffer_t *):
Address aligned to the size of the command_buffer_t struct, for efficient data access.