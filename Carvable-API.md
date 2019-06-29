**BlockChiseler** can be used to make blocks that can be chiseled to different variants of itself using items specified from a tag. The chiseled blocks should be added to a list including the original block in the start.

**Example**
```java
class ChiselerInit {
    
    static void init() {
        List<Block> chiseledBlocks = new ArrayList<>();
        chiseledBlocks.add(Blocks.STONE);
        chiseledBlocks.add(Blocks.COBBLESTONE);
        chiseledBlocks.add(Blocks.STONE_BRICKS);
        BlockChiseler.create(new Identifier("modid", "chiseled_blocks"), Tags.SHEARS, chiseledBlocks);
    }


    static class Tags {
        static final Tag<Item> SHEARS = new ItemTags.CachingTag(new Identifier("modid", "name_of_the_tag_file"));
    }

}
```

After you have created a class where you register the chiseled blocks and do BlockChiseler.create you have to do 
```java
BlockChiseler.setup();
``` 
in the class you have as your main class.

Lastly you need to make a json in ``src/main/resources/data/"modid"/tags/items`` with the name you had when registering the blocks which should look kind of like this as an example
```json
{
	"replace": false,
	"values": [
		"minecraft:shears"
	]
}
```