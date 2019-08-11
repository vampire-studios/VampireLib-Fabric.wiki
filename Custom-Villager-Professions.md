This libmod allows you to add new custom villager professions and also custom villager biome types.

To add a new villager profession you first needs to make a "Point Of Interest" also called POI. To make a custom POI you can do like this as an example:
```java
public static final PointOfInterestType TEST_POI = PointOfInterestRegistry.register("modid", new PointOfInterestTypeCustom("test_poi", PointOfInterestTypeCustom.getAllStatesOf(Blocks.BONE_BLOCK), 1, null, 1));
```

Then when you have created the new POI you can then make the main profession which could be like this as an example
```java
public static final VillagerProfession TEST_PROFESSION = VillagerProfessionRegistry.register(new Identifier("modid", "test"), TEST_POI , ImmutableSet.of(), ImmutableSet.of());
```