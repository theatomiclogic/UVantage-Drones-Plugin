![UVantage Drones: drone deliveries for your shop](images/steam_header.png)

# UVantage Drones: drone deliveries for your shop

A shop plugin and mod for Unturned 3.26 servers. Order goods on a laptop, a drone flies them to your landing pad, and you sell them from racks and shelves.

**[Download UVantage-Drones-Plugin.zip](../../releases/latest/download/UVantage-Drones-Plugin.zip)**

By downloading, you agree to the [UVantage Terms of Service](https://uvantage.net/terms).

![From the order to the sale](images/steam_steps.png)

![The order screen and the upgrades](images/steam_screens.png)

## Install

You need an Unturned server with RocketMod.

1. Unzip the download into `Servers/<YourServer>/`, so the files land in its `Rocket` and `Bundles` folders:
   - `Rocket/Plugins/UVantageDrones.dll`
   - `Bundles/UVantageDrones/`
2. Players need the mod files too. On a public server they get them from the Steam Workshop: put the Workshop ID of the mod into `File_IDs` in `Servers/<YourServer>/WorkshopDownloadConfig.json` and delete `Bundles/UVantageDrones` again. Do not use both at once.
3. Restart the server. It writes `Rocket/Plugins/UVantageDrones/UVantageDrones.configuration.xml`.

**Updating?** Replace the plugin and the mod together and restart. Your settings stay.

## Change the name and the colour
In the configuration file, then `/rocket reload UVantageDrones`:

| Setting | What it is |
|---|---|
| `BrandLine1`, `BrandLine2` | the two lines of the shop name, "DRONE" / "DEPOT" |
| `AccentColor` | the one colour of all screens, for example `#F2B035` |
| `DeliveryTitle` | title of the delivery bar |

Every other text is in `UVantageDrones.en.translation.xml`.

## First shop
Item IDs for `/give`: laptop 32456, landing pad 32450, stock shelf 32464, clothing rack 32460, hat stand 32461, gun rack 32462, display shelf 32463, sewing machine 32465, gun workbench 32466, mop 32467, open sign 32469, disks 32475 (Clothing), 32476 (Guns). Racks, benches, mop, sign and disks are also sold under Supplies.

1. Put the pad under open sky and the laptop on a table or counter. Press F on the laptop: the camera moves to its screen and the shop opens. Click beside the window or walk away to close it.
2. Pick items, review, place the order. The drone lands the box on the pad. When you order more than fits into one box, it brings a pallet with up to 4 boxes.
3. F takes the box in both hands. F on a stock shelf or rack unloads it in 3 seconds; left click puts it down. Crouch and press F to open a box where it stands.
4. Put items in a rack: they hang on it. F on one sets its price. Customers press F to buy, and you are paid even when you are offline.

## All functions
- **Catalogue** with 8 categories and 74 entries, stock for each player, restock timer, "low stock" and "sold out".
- **Deals** every 5 minutes: 20 to 40 % off, items at 55 to 78 % condition.
- **Drone delivery** with a live countdown. A blocked pad makes the drone wait, retry and finally refund. Drones can be shot down; the boxes then lie there for anyone.
- **Pallets**: a box holds 8 x 5 fields. Larger orders come as 2, 3 or 4 boxes on a pallet under the same drone. Take the boxes off one by one; the empty pallet goes away by itself. The next drone waits until the pad is free.
- **Supplies** go straight to the inventory.
- **Racks and shelves** showing the real items, price screen, customer screen, price tag when you look at an item.
- **Open sign**: switched off, the shop does not sell.
- **Dirt** appears near racks; three scrubs with the mop clean it for a small reward.
- **Sewing machine** repairs clothing with cloth, **gun workbench** repairs guns and melee weapons with metal scrap: put both inside and close it.
- **Upgrades**: more orders at once, faster delivery, more stock. **Disks** unlock Clothing and Guns.

## Money
`Payment`: `Auto` (Uconomy when installed, otherwise experience), `Uconomy`, `Experience` or `Free`. With experience, prices are multiplied by `ExperiencePriceScale`.

## Size of an order
`MaxBoxesPerOrder`: 1 to 4 boxes, 4 is the standard value. With 1 there are no pallets and every order is one box.

## Catalogue entries
`<Entry Category="Food" Name="Canned Beans" Price="60" Stock="24" Icon="beans" Items="13x1" />`
`Items` = item IDs or GUIDs with amounts, like `13x2, 95`; mod items work too. `Stock="0"` = no limit. A category's `Delivery` is `Box` or `Inventory`. An entry must fit into `MaxBoxesPerOrder` boxes. Entries that are wrong are skipped with a warning in the log.
Picture names for `Icon`: beans soup mre chips bacon granola water milk orange medkit bandage dressing antibiotics painkillers syrup adrenaline morphine vaccine plank scrap sheet bar nails bricks rope cloth tape wire gas wrench carjack mag gun pack binoculars grenade cash box kit_starter kit_medic kit_builder kit_camp kit_mechanic kit_rations kit_ammo hoodie_orange hoodie_purple hoodie_black plaid tee jeans cargo vest cap fedora bandana shades eaglefire colt cobra schofield bluntforce mag_cobra mag_colt mag_schofield shells rack_clothes rack_hats rack_guns shelf stock sewing bench mop sign pad disk_clothing disk_guns

## Commands and permissions
| Command | Permission |
|---|---|
| `/drone status`, `/drone cancel`, `/drone help` | `drone` |
| `/drone` (order without a laptop) | `drone` + `drone.remote` |
| `/drone test` (free test box; `/drone test 4` = a pallet of 4 boxes), `/drone depot` (drones start from where you stand), `/drone dirt` | `drone` + `drone.admin` |

## For other plugins
`UVantageDrones.DroneApi`: `Send(...)` (more than one box of items comes on a pallet), `OrderPlaced`, `OrderDelivered`, `ItemSold`.

## Good to know
- Coming from 1.1.0 or older? Cars can no longer be ordered. Replace the mod and the plugin together: car entries in your settings file are skipped, and a car that was still on its way is paid back.
- IDs 32450 to 32481 are used.
- Do not run the mod without the plugin: the laptop and racks are then ordinary storages.
- Catalogue pictures are renders of the game's own items. The shop props are original models. Font: Inter (licence included). Sounds and licences: see [CREDITS.md](CREDITS.md).

## Other UVantage downloads

- [UVantage Garage: vehicles as toy cars](https://github.com/theatomiclogic/UVantage-Garage-Plugin)
- [K9 Mod plugin](https://github.com/theatomiclogic/K9-Mod-Plugin)

## Help

Questions or bugs: open an issue here, or ask in the [UVantage Discord](https://discord.gg/NuktZyWCWX). You don't need Discord to download anything.

## Terms

Free to use. By using this you agree to the [UVantage Terms of Service](https://uvantage.net/terms).
