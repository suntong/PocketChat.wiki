
### Summary

- To send short messages between machines, use the [PocketChat](https://github.com/suntong/PocketChat).
- To send files between machines, use the PocketWeb, i.e., [OpenSesame](https://github.com/suntong/OpenSesame).

### [PocketChat](https://github.com/suntong/PocketChat)

Machine A (DNS named `MofA`): 

```sh
chat-server &

# then 
chat-client
```

Machine B:

```
chat-client MofA
```

Sample session:

```
Input your name: B
You are B
A: fafi34f
afafafafasf
B: afafafafasf
-- A has left
-- A has arrived
2023/07/08 08:03:28 done
```

