To access QuickShopAPI, you should use QuickShopAPI interface. 
## Gets API object
```Java
Plugin quickshopPlugin = Bukkit.getPluginManager().getPlugin("QuickShop");
if(quickshopPlugin != null && quickshopPlugin.isEnabled()){
  QuickShopAPI quickshopApi = (QuickShopAPI)quickshopPlugin;
}
```


