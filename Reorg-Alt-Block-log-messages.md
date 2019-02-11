 Reorg/Alt Block daemon log messages  
 Neptune Research, 2-9-19  


# Reorg
 
## Table ```msg_reorg```

| Column | Type | Used for Reorg Message Type | Description |
| - | - | - | - |
| sourceId | int | ALL | Node id | 
| msgReorgType | int | ALL | 1 = Alt Block Is Checkpoint, 2 = Normal Reorg |
| altChainHeight | int | ALL | - |
| mainChainHeight | int | ALL | - |
| altBlockHeight | int | 1 | - |
| mainChainCumDifficulty | int | 2 | - |
| altChainSize | int | 2 | - |
| altBlockCumDifficulty | int | 2 | - |


## Message (Type 1): Alt Block Is Checkpoint (1 line)

What are checkpoints?   
From ```checkpoints/checkpoints.h```:

```
* A checkpoint is a pre-defined hash for the block at a given height.
* Some of these are compiled-in, while others can be loaded at runtime
* either from a json file or via DNS from a checkpoint-hosting server.
```

Log message source:   
```cryptonote_core/blockchain.cpp:1574 (Blockchain::handle_alternative_block)```

```
// FIXME: is it even possible for a checkpoint to show up not on the main chain?
if(is_a_checkpoint)
{
    //do reorganize!
    MGINFO_GREEN("###### REORGANIZE on height: " << alt_chain.front()->second.height << " of " << m_db->height() - 1 << ", checkpoint is found in alternative chain on height " << bei.height);
    ...
```

Message parameters:
```
0 = '###### REORGANIZE on height: '
1 = altChainHeight
2 = ' of '
3 = mainChainHeight
4 = ', checkpoint is found in alternative chain on height '
5 = altBlockHeight
```


## Message (Type 2): Normal Reorg (2 lines)

Log message source:  
```cryptonote_core/blockchain.cpp:1590 (Blockchain::handle_alternative_block)```

```
MGINFO_GREEN("###### REORGANIZE on height: " << alt_chain.front()->second.height << " of " << m_db->height() - 1 << " with cum_difficulty " << m_db->get_block_cumulative_difficulty(m_db->height() - 1) << std::endl << " alternative blockchain size: " << alt_chain.size() << " with cum_difficulty " << bei.cumulative_difficulty);
```

Message parameters:
```
0 = '###### REORGANIZE on height: '
1 = altChainHeight
2 = ' of '
3 = mainChainHeight
4 = ' with cum_diffuculty '
5 = mainChainCumDifficulty
6 = NEXT LINE
7 = ' alternative blockchain size: '
8 = altChainSize
9 = ' with cum_difficulty '
10 = altBlockCumDifficulty
```


# Alt Block

## Table ```msg_altblock```

| Column | Type | isAdded | Description |
| - | - | - | - |
| sourceId | int | ALL | Node id | 
| isAdded | int | ALL | 1 = Added, 0 = Rejected |
| altChainHeight | int | 1 | - |
| altBlockHash | string | ALL | - | 
| altBlockPow | string | 1 | - |
| altBlockDifficulty | int | 1 | - |
| altBlockHeight | int | 0 | - |
| isParentAlt | bool | 0 | - |
| isParentMain | bool | 0 | - |
| parentBlockHash | string | 0 | - |
| parentChainTailHash | string | 0 | - |
| parentChainHeight | int | 0 | - |


## Message: Alt Block Added (4 lines)

Log message source:

```cryptonote_core/blockchain.cpp:1601 (Blockchain::handle_alternative_block)```

```
MGINFO_BLUE("----- BLOCK ADDED AS ALTERNATIVE ON HEIGHT " << bei.height << std::endl << "id:\t" << id << std::endl << "PoW:\t" << proof_of_work << std::endl << "difficulty:\t" << current_diff);
```

Message parameters:

```
0 = '----- BLOCK ADDED AS ALTERNATIVE ON HEIGHT '
1 = altChainHeight
2 = NEXT LINE
3 = 'id:\t'
4 = altBlockHash
5 = NEXT LINE
6 = 'PoW:\t'
7 = altBlockPow
8 = NEXT LINE
9 = 'difficulty:\t'
10 = altBlockDifficulty

```


## Message: Alt Block Rejected (1 line)

Log message source:
```cryptonote_core/blockchain.cpp:1609 (Blockchain::handle_alternative_block)```

```
MERROR_VER("Block recognized as orphaned and rejected, id = " << id << ", height " << block_height
    << ", parent in alt " << (it_prev != m_alternative_chains.end()) << ", parent in main " << parent_in_main
    << " (parent " << b.prev_id << ", current top " << get_tail_id() << ", chain height " << get_current_blockchain_height() << ")");
```

Message parameters:

```
0 = 'Block recognized as orphaned and rejected, id = '
1 = altBlockHash
2 = ', height '
3 = altBlockHeight
4 = ', parent in alt '
5 = isParentAlt
6 = ', parent in main '
7 = isParentMain
8 = ' (parent '
9 = parentBlockHash
10 = ', current top '
11 = parentChainTailHash
12 = ', chain height '
13 = parentChainHeight
14 = ')'
```