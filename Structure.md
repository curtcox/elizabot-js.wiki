This is a simplified diagram of the program structure.
There are 3 main parts to understand.
- Static rules loaded during setup
- Setup code that creates the static data structures from the rules
- Runtime that responds to user inputs 

![eliza](https://github.com/user-attachments/assets/71bd01c8-6588-4cd7-80af-b6385df6c714)

```dot
digraph ElizaBotDiagram {
    // Graph styling
    graph [rankdir=LR, fontname="Arial" splines=ortho];
    node [shape=box, style=filled, fillcolor=lightblue, fontname="Arial"];
    edge [fontname="Arial"];
    

    subgraph cluster_setup {
        label="Setup"
        constructor [label="constructor"];
        reset [label="reset"];
        _init [label="_init"];
    }
    
    subgraph cluster_runtime {
        label="Runtime"
        transform [label="transform"];
        _execRule [label="_execRule"];
        _postTransform [label="_postTransform"];
        _getRuleIndexByKey [label="_getRuleIndexByKey"];
        _memSave [label="_memSave"];
        _memGet [label="_memGet"];
    }

    // Data Structures
    subgraph cluster_data {
        label="Data Structures";
        style=filled;
        fillcolor=lightcyan;

        elizaPres [shape=ellipse];
        elizaPosts [shape=ellipse];
        elizaSynons [shape=ellipse];
        elizaKeywords [shape=ellipse];
        elizaPostTransforms [shape=ellipse];
        pres [shape=ellipse];
        posts [shape=ellipse];
        preExp [shape=ellipse];
        postExp [shape=ellipse];
    }
    
    // Runtime State
    subgraph cluster_runtime_state {
        label="Runtime State";
        style=filled;
        fillcolor=lightsalmon;

        mem [shape=ellipse];
        lastchoice [shape=ellipse];
        sentence [shape=ellipse];
    }

    // Function to function calls
    constructor -> _init [color=blue constraint=false];
    constructor -> reset [color=blue constraint=false];
    
    transform -> _execRule [color=blue];
    transform -> _memGet [color=blue];

    _execRule -> _getRuleIndexByKey [color=blue];
    _execRule -> _execRule [color=blue, style=dashed];  // recursive
    _execRule -> _postTransform [color=blue];
    _execRule -> _memSave [color=blue];
    
    reset -> elizaKeywords [color=green constraint=false];
    
    _init -> elizaSynons [color=green];
    _init -> elizaKeywords [color=green, color=red];  // both read and modify
    _init -> elizaPres [color=green];
    _init -> elizaPosts [color=green];
    _init -> pres [color=red];
    _init -> posts [color=red];
    _init -> preExp [color=red];
    _init -> postExp [color=red];

    transform -> preExp [color=green constraint=false];
    transform -> pres [color=green constraint=false];
    transform -> sentence [color=red constraint=false];
    transform -> elizaKeywords [color=green constraint=false];
    
    _execRule -> elizaKeywords [color=green constraint=false];
    _execRule -> sentence [color=green constraint=false];
    _execRule -> lastchoice [color=green, color=red];
    _execRule -> postExp [color=green constraint=false];
    _execRule -> posts [color=green constraint=false];
    
    _postTransform -> elizaPostTransforms [color=green constraint=false];

    _getRuleIndexByKey -> elizaKeywords [color=green constraint=false];
    
    _memSave -> mem [color=red constraint=false];

    _memGet -> mem [color=green, color=red constraint=false];
}
```

# See
- [[Parts]]