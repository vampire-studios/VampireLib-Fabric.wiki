**BlockChiseler** can be used to make blocks that can be chiseled to different variants of itself using items specified from a tag. The chiseled blocks should be added to a list including the original block in the start.

**Example**
```java
class PumpkinInit {

    static void init() {
        List<Block> carvedPumpkins = new ArrayList<>(CarvedFaceTypes.values().length + 1);
        carvedPumpkins.add(Blocks.CARVED_PUMPKIN);
        List<Block> jackOLanterns = new ArrayList<>(CarvedFaceTypes.values().length + 1);
        jackOLanterns.add(Blocks.JACK_O_LANTERN);
        for(CarvedFaceTypes carvedFaceType : CarvedFaceTypes.values()) {
            final String name = carvedFaceType.asString();
            Block pumpkin = RegistryUtils.register(new NeutroniaCarvedPumpkinBlock(false), new Identifier(MOD_ID, "carved_" + name + "_pumpkin"));
            Block lantern = RegistryUtils.register(new NeutroniaCarvedPumpkinBlock(true), new Identifier(MOD_ID,  name + "_jack_o_lantern"));
            carvedPumpkins.add(pumpkin);
            jackOLanterns.add(lantern);
        }
        BlockChiseler.create(new Identifier(Neutronia.MOD_ID, "carved_pumpkins"), NeutroniaTags.SHEARS, carvedPumpkins);
        BlockChiseler.create(new Identifier(Neutronia.MOD_ID, "jack_o_lanterns"), NeutroniaTags.SHEARS, jackOLanterns);
    }

}
```

After you have created a class where you register the chiseled blocks and do BlockChiseler.create you have to do 
```java
BlockChiseler.setup();
``` 
in the class you have as your main class