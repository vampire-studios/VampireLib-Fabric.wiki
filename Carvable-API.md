**BlockChiseler** can be used to make blocks that can be chiseled to different variants of itself using items specified from a tag. The chiseled blocks should be added to a list including the original block in the start.

**Example**
```java
public class ChiselerInit {

    public static void init() {
        List<Block> chiseledBlocks = Lists.newArrayList(Blocks.STONE, Blocks.COBBLESTONE, Blocks.STONE_BRICKS);
        BlockChiseler.create(new Identifier("modid", "chiseled_blocks"), Items.SHEARS, chiseledBlocks);
    }

}
```

Now you just need to call this in either your main class or add it to the entrypoints