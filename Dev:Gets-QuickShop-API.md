To access QuickShopAPI, you should use QuickShopAPI interface. 
## Gets API object
```Java
QuickShopAPI.getXXXXX();
```
Unless necessary, you never should use `QuickShop.instance`.


## An exception was thrown
If you calling a method before API was set up by our plugin, you will get nothing. So make sure you code running after QuickShop.onLoaded() called by Bukkit Plugin Loader.



