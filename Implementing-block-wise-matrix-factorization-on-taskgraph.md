Block-wise optimization is a popular solution for matrix factorization, it can be used to solve MF with different loss function and constraints. Some of these combination even has their own name: Alternating Least Square.

Assuming that we have MxN observation matrix A, and we want to approximate with the product of two matrix D*T, where D,T is of dimension MxK and KxN. The general idea is then simply alternate between a). fixing D while find better T  and b). fixing T while find better D.

I describe the rest of plan under topic modeling framework, A is then document by row, and word by column, D is mixing proportions, and T is topic model. There can be many different loss functions, and different conditions, we will only assume that we can compute gradient on loss function.

To scale the factorization, we need to keep two copies of the A. One copy is original matrix A, sharded by row (document), another copy is transpose of A, sharded by original column of A(word). This basically means that we will have two types of tasks in the task graph. Row task is used to hold document shard, or row slices for both A and D, but have access to entire T. On the other hand, column task is used to hold word shard, or column slices for both A and T, but have access to entire D. Hopefully by now, it is clear that we can do optimization for D and T, locally in row task and column task respectively. One also note that we might not want to have these two tasks on different machine as it would result in half of machine are idle. Depending on how data are distributed across shards one might be able to use combined task do row task in even epoch and column task in odd epoch. By either way, we need to address the parameter sharing.

Take row task as example, at beginning of its work, it need potentially all of T shards. The easiest thing to do is simply have a fully connect bipartite going from T shards to row task and I think that is what we should try. We do not even need broadcast variable or accumulators in this case.

Assuming that we have the A presharded in both row and column in the same number of shards, say K, the task graph based implementation would have two tasks, one ManagerTask decide when all WorkerTask move to next epoch, and WorkerTask get hold of one row shard and one column shard of A. The optimization start with each WorkerTask randomly initialize its copy of D and T, and then solve say D by fixing T, report to ManagerTask when it is done. After ManagerTask decide that all Worker need to move to next epoch, each node then start to pull all D shards from all other workers, and and solve T by fixing D. This got carried out until fixed number of iterations. 

The topology is ManagerTask connects to all WorkerTask. Note that this design does not take into consideration of long tail nature of word distribution. We will deal with it as we learn more.


***

## Time series

1. `EnterEpoch`. then the task initializes tmp data and sends data requests to neighbors.
1. `getT` or `getD`. the event is generated in `GetTShard` and `GetDShard`, which are exposed interfaces for grpc service. The task just push sharded T/D data to the request event's `ret` channel. `GetTShard` or `GetDShard` receives the T/D shard via `ret` channel in its request event. Then the method wraps the shard in a `pb.Response` to return it via grpc.
1. `DataReady` is invoked when GetT/DShard response comes via grpc. We put the matrix shard data to a map and count the num of items in the map. When all neighbors responded, we start a goroutine to update T/D shard.
1. In the goroutine that updates T/D shard, we first check if the loss is fully initialized. If not, we allocate the tmp data. If the loss is initialized, we invoke the optimizer to find a better parameter. After is has been minimized, we push an event to the `updateDone` channel.
1. We invoke a goroutine to dump the updated result for checkpointing. At the same time, we flag meta to signal that the local computation has finished.
1. `MetaReady` is invoked when a task signals its completion. The master task (taskID == 0) counts the metaReady and when everyons is ready, it signals the completion of the epoch. Then we are going to next round.
