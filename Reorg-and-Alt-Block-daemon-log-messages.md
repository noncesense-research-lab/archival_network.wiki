# Reorg and Alt Block daemon log messages
Neptune Research  
Last updated: 2-17-18

## Reorg
 
### Message (Type 1): Alt Block Is Checkpoint

Log message source:   
```cryptonote_core/blockchain.cpp:~1630 (Blockchain::handle_alternative_block)```

```
// FIXME: is it even possible for a checkpoint to show up not on the main chain?
if(is_a_checkpoint)
{
    //do reorganize!
    MGINFO_GREEN("###### REORGANIZE on height: " << alt_chain.front()->second.height << " of " << m_db->height() - 1 << ", checkpoint is found in alternative chain on height " << bei.height);
    ...
```

Log message size: ```1 line```  
  
Log level: ```INFO```    
Log category: ```global```  
Daemon log level required: ```0 (via global:INFO)``` 

Message parameters:

| n | Value | Type |
| - | - | - |
| 1 | ```'###### REORGANIZE on height: '``` |  |
| 2 | altChainHeight | ```uint64_t``` |
| 3 | ```' of '``` |  |
| 4 | mainChainHeight | ```uint64_t``` |
| 5 | ```', checkpoint is found in alternative chain on height '``` |  |
| 6 | altBlockHeight | ```uint64_t``` |

Extra: What are checkpoints?    From ```checkpoints/checkpoints.h```:

```
* A checkpoint is a pre-defined hash for the block at a given height.
* Some of these are compiled-in, while others can be loaded at runtime
* either from a json file or via DNS from a checkpoint-hosting server.
```

### Message (Type 2): Normal Reorg

Log message source:  
```cryptonote_core/blockchain.cpp:~1642 (Blockchain::handle_alternative_block)```

```
MGINFO_GREEN("###### REORGANIZE on height: " << alt_chain.front()->second.height << " of " << m_db->height() - 1 << " with cum_difficulty " << m_db->get_block_cumulative_difficulty(m_db->height() - 1) << std::endl << " alternative blockchain size: " << alt_chain.size() << " with cum_difficulty " << bei.cumulative_difficulty);
```

Log message size: ```2 lines```  
  
Log level: ```INFO```  
Log category: ```global```  
Daemon log level required: ```0 (via global:INFO)``` 

Message parameters:

| n | Value | Type |
| - | - | - |
| 1 | ```'###### REORGANIZE on height: '``` |
| 2 | altChainHeight | ```uint64_t``` |
| 3 | ```' of '``` |
| 4 | mainChainHeight | ```uint64_t``` |
| 5 | ```' with cum_diffuculty '``` |
| 6 | mainChainCumDifficulty | ```uint64_t``` |
| 7 | | Line break |
| 8 | ```' alternative blockchain size: '``` |
| 9 | altChainSize | ```uint64_t``` |
| 10 | ```' with cum_difficulty '``` |
| 11 | altBlockCumDifficulty | ```uint64_t``` |


## Alt Block

### Message: Alt Block Added (4 lines)

Log message source:  
```cryptonote_core/blockchain.cpp:~1653 (Blockchain::handle_alternative_block)```

```
MGINFO_BLUE("----- BLOCK ADDED AS ALTERNATIVE ON HEIGHT " << bei.height << std::endl << "id:\t" << id << std::endl << "PoW:\t" << proof_of_work << std::endl << "difficulty:\t" << current_diff);
```

Log message size: ```4 lines```  
  
Log level: ```INFO```  
Log category: ```global```  
Daemon log level required: ```0 (via global:INFO)``` 

Line 1 parameters:

| n | Value | Type |
| - | - | - |
| 1 | ```'----- BLOCK ADDED AS ALTERNATIVE ON HEIGHT '``` |  |
| 2 | altChainHeight | ```uint64_t``` |
| 3 | | Line break |
| 4 | ```'id:\t'``` |  |
| 5 | altBlockHash | ```char[64]``` |
| 6 | | Line break |
| 7 | ```'PoW:\t'``` |  |
| 8 | altBlockPow | ```char[64]``` |
| 9 | | Line break |
| 10 | ```'difficulty:\t'``` |  |
| 11 | altBlockDifficulty | ```uint64_t``` |


### Message: Alt Block Rejected (1 line)

Log message source:  
```cryptonote_core/blockchain.cpp:~1661 (Blockchain::handle_alternative_block)```

```
MERROR_VER("Block recognized as orphaned and rejected, id = " << id << ", height " << block_height
    << ", parent in alt " << (it_prev != m_alternative_chains.end()) << ", parent in main " << parent_in_main
    << " (parent " << b.prev_id << ", current top " << get_tail_id() << ", chain height " << get_current_blockchain_height() << ")");
```

Log message size: ```1 line```  
  
Log level: ```ERROR```  
Log category: ```verify```  
Daemon log level required: ```1 (via *:INFO)``` 

Message parameters:

| n | Value | Type |
| - | - | - |
| 1 | ```'Block recognized as orphaned and rejected, id = '``` |  |
| 2 | altBlockHash | ```char[64]``` |
| 3 | ```', height '``` |  |
| 4 | altBlockHeight | ```uint64_t``` |
| 5 | ```', parent in alt '``` |  |
| 6 | isParentAlt | ```bool ('1','0')``` |
| 7 | ```', parent in main '``` |  |
| 8 | isParentMain | ```bool ('1','0')``` |
| 9 | ```' (parent '``` |  |
| 10 | parentBlockHash | ```char[64]``` |
| 11 | ```', current top '``` |  |
| 12 | parentChainTailHash | ```char[64]``` |
| 13 | ```', chain height '``` |  |
| 14 | parentChainHeight | ```uint64_t``` |
| 15 | ```')'``` |  |


## SQL table examples

### Table ```msg_reorg```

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


### Table ```msg_altblock```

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