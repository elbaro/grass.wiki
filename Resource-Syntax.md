You can specify worker resource capacity in three ways.

1. a single integer
`{gpu:4}`
This means you have 4 gpus, each with capacity 1. Equivalent to `gpu:{'0':1,'1':1,'2':1,'3':1}`.

2. A list of floats
`{hdd:[32,64,128]}`
This means you have 3 hdds, with capacity 32, 64, 128. Equivalent to `hdd:{'0':32,'1':64,'2':128}`.

3. A dict of string:float
`{gpu:{'2':1,'4':1}}`
This means you have 2 gpus, with names '2' and '4'. {gpu} in your command line will be replaced with '2' and '4'. Useful if your resource is not 0-indexed or you want only a subset of resource.

When you enqueue a job, it is always `{resource_type1: amount1, resource_type2: amount2, ..}`.

If you write `{RAM:512}`, this means you have RAM0~RAM511 each with capacity 1. You probably want `{RAM:[512]}`, which represents RAM0 with capacity 512.
