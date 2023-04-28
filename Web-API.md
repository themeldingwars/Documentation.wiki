# Web API

Besides the [[Lua API]] Firefall uses a rather extensive web API for most of the actions that work with the backend.

## Old list

```
http://operator.firefallthegame.com/api/v1/products/Firefall_Beta
https://operator.firefallthegame.com/check?environment=beta&build=1710

https://ingame-v01-ew1.firefallthegame.com/api/v1/characters/16840568928077054/session_count
https://ingame-v01-ew1.firefallthegame.com/api/v1/inventory/positions.json
https://ingame-v01-ew1.firefallthegame.com/api/v1/oracle/ticket
https://ingame-v01-ew1.firefallthegame.com/api/v1/server/list
https://ingame-v01-ew1.firefallthegame.com/api/v1/vendor/10/products.json
https://ingame-v01-ew1.firefallthegame.com/api/v1/vendor/17/products.json
https://ingame-v01-ew1.firefallthegame.com/api/v1/vendor/22/products.json
https://ingame-v01-ew1.firefallthegame.com/api/v1/vendor/28/products.json
https://ingame-v01-ew1.firefallthegame.com/api/v1/vendor/30/products.json
https://ingame-v01-ew1.firefallthegame.com/api/v1/vendor/52/products.json
https://ingame-v01-ew1.firefallthegame.com/api/v1/vendor/52/purchase
https://ingame-v01-ew1.firefallthegame.com/api/v2/accounts/current/status
https://ingame-v01-ew1.firefallthegame.com/api/v2/accounts/login
https://ingame-v01-ew1.firefallthegame.com/api/v2/characters/16840568928077054/battleframes/76336/constraint_levels
https://ingame-v01-ew1.firefallthegame.com/api/v2/characters/16840568928077054/battleframes/76336/constraint_levels/upgrade
https://ingame-v01-ew1.firefallthegame.com/api/v2/characters/16840568928077054/unlocks/tech_trees
https://ingame-v01-ew1.firefallthegame.com/api/v2/characters/16840568928077054/visuals
https://ingame-v01-ew1.firefallthegame.com/api/v2/characters/list
https://ingame-v01-ew1.firefallthegame.com/api/v3/characters/16840568928077054/garage_slots
https://ingame-v01-ew1.firefallthegame.com/api/v3/characters/16840568928077054/garage_slots/184535131
https://ingame-v01-ew1.firefallthegame.com/api/v3/characters/16840568928077054/inventories/bag
https://ingame-v01-ew1.firefallthegame.com/api/v3/characters/16840568928077054/inventories/crafting
https://ingame-v01-ew1.firefallthegame.com/api/v3/characters/16840568928077054/inventories/gear/items
https://ingame-v01-ew1.firefallthegame.com/api/v3/characters/16840568928077054/items/repair
https://ingame-v01-ew1.firefallthegame.com/api/v3/characters/16840568928077054/manufacturing/certs
https://ingame-v01-ew1.firefallthegame.com/api/v3/characters/16840568928077054/manufacturing/preview
https://ingame-v01-ew1.firefallthegame.com/api/v3/characters/16840568928077054/manufacturing/workbenches
https://ingame-v01-ew1.firefallthegame.com/api/v3/characters/16840568928077054/manufacturing/workbenches/22241672457018871/load
https://ingame-v01-ew1.firefallthegame.com/api/v3/characters/16840568928077054/manufacturing/workbenches/22241672457018871/unload
https://ingame-v01-ew1.firefallthegame.com/api/v3/characters/16840568928077054/titles
https://ingame-v01-ew1.firefallthegame.com/api/v3/characters/16840568928077054/tutorial_status
https://ingame-v01-ew1.firefallthegame.com/api/v3/daily_rewards
https://ingame-v01-ew1.firefallthegame.com/api/v3/garage_slots/battleframes_for_sale
https://ingame-v01-ew1.firefallthegame.com/api/v3/ui_actions
https://ingame-v01-ew1.firefallthegame.com/armies/1271131.json
https://ingame-v01-ew1.firefallthegame.com/assets/in-game/application-7d1ad940731e569d9cfcc8dec5538f1f.js
https://ingame-v01-ew1.firefallthegame.com/characters/data
https://ingame-v01-ew1.firefallthegame.com/inventory/resource_quantities.json
https://ingame-v01-ew1.firefallthegame.com/inventory/wallet_balance.json
https://ingame-v01-ew1.firefallthegame.com/login_alerts
https://ingame-v01-ew1.firefallthegame.com/matchmaker/join_pvp.js?_=1380208289943
https://ingame-v01-ew1.firefallthegame.com/matchmaker/replay_matches.js?_=1380208306314
https://ingame-v01-ew1.firefallthegame.com/panelmanager
https://ingame-v01-ew1.firefallthegame.com/tooltip-container.html
https://ingame-v01-ew1.firefallthegame.com/tooltip.html
https://ingame-v01-ew1.firefallthegame.com/zone_setting/join_melding.js?_=1380208127047

https://market.firefallthegame.com/
https://market.firefallthegame.com/api/v1/buy/94028021
https://market.firefallthegame.com/api/v1/item_display_attributes
https://market.firefallthegame.com/api/v1/listings/94271121/reap
https://market.firefallthegame.com/api/v1/market_categories
https://market.firefallthegame.com/api/v1/my_listings
https://market.firefallthegame.com/api/v1/resources/85487/stat_names
https://market.firefallthegame.com/api/v1/search?query=category:82%20sort:price_cy:asc&page=1&per_page=10
https://market.firefallthegame.com/api/v1/search?query=category:82%20sort:price_cy:asc&page=1&per_page=10
https://market.firefallthegame.com/api/v1/search?query=category:82%20string:petro%20sort:price_cy:asc&page=1&per_page=10
https://market.firefallthegame.com/api/v1/search?query=category:82&page=1&per_page=10
https://market.firefallthegame.com/api/v1/search?query=string:petro%20sort:price_cy:asc&page=1&per_page=10
https://market.firefallthegame.com/api/v1/search?query=string:petro%20sort:price_per_unit:asc&page=1&per_page=10
https://market.firefallthegame.com/ingame/buy
https://market.firefallthegame.com/ingame/sell
https://market.firefallthegame.com/items
https://market.firefallthegame.com/resources
```

## See also

* [[Lua API]]
* [[URLs]]

## References

* [Official Firefall wiki](http://firefall-wiki.com/w/Category:Web_API)
* [REST API documentation](http://docs.firefall.apiary.io/)