This lib mod allows you to add new custom villager professions and also custom villager biome types.

To add a new villager profession you first needs to make a "Point Of Interest" also called POI. To make a custom POI you can do like this as an example:
```java
public static final PointOfInterestType TEST_POI = PointOfInterestRegistry.register("modid", new PointOfInterestTypeCustom("test_poi", PointOfInterestTypeCustom.getAllStatesOf(Blocks.BONE_BLOCK), 1, null, 1));
```

Then when you have created the new POI you can then make the main profession which could be like this as an example
```java
public static final VillagerProfession TEST_PROFESSION = VillagerProfessionRegistry.register(new Identifier("modid", "test"), TEST_POI , ImmutableSet.of(), ImmutableSet.of());
```

The different parameters for PointOfInterestRegistry is first a modid which would be used when registering it and then it would be a new instance of PointOfInterestTypeCustom which is a custom class we had to add because the vanilla one is private.

And the different parameters for VillagerProfessionRegistry is first an Identifier which would tell the modid the profession would be saved under and also the name for the profession, then it would take a PointOfInterestType which is where you can use the custom POI you made, then after that it takes an ImmutableSet of items that it can gather which in vanilla is mostly used for farmers, and lastly it takes an ImmutableSet of blocks which can be it's secondary job sites.

Example of how you can add custom trades for your new custom villager profession
```java
TradeOffers.PROFESSION_TO_LEVELED_TRADE.put(ModVillagers.TEST_PROFESSION, TradeOfferFactories.TradingUtils.copyToFastUtilMap(
                ImmutableMap.of(
                        1, new TradeOffers.Factory[]{
                                new TradeOfferFactories.BuyItemFactory(Items.RED_DYE, 18, 22, 2),
                                new TradeOfferFactories.BuyItemFactory(Items.GREEN_DYE, 18, 22, 2),
                                new TradeOfferFactories.BuyItemFactory(Items.PURPLE_DYE, 18, 22, 2),
                                new TradeOfferFactories.BuyItemFactory(Items.CYAN_DYE, 18, 22, 2),
                                new TradeOfferFactories.BuyItemFactory(Items.LIGHT_GRAY_DYE, 18, 22, 2),
                                new TradeOfferFactories.BuyItemFactory(Items.GRAY_DYE, 18, 22, 2)
                        },
                        2, new TradeOffers.Factory[]{
                                new TradeOfferFactories.SellItemFactory(Items.WHITE_BANNER, 3, 1, 15),
                                new TradeOfferFactories.SellItemFactory(Items.BLUE_BANNER, 3, 1, 15),
                                new TradeOfferFactories.SellItemFactory(Items.LIGHT_BLUE_BANNER, 3, 1, 15),
                                new TradeOfferFactories.SellItemFactory(Items.RED_BANNER, 3, 1, 15),
                                new TradeOfferFactories.SellItemFactory(Items.PINK_BANNER, 3, 1, 15),
                                new TradeOfferFactories.SellItemFactory(Items.GREEN_BANNER, 3, 1, 15)
                        }
                )
        ));
```