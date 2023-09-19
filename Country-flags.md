First of all, go to module/mod_countryflags.php and change **line 57** to be an absolute path **from root** to **module/geoip/GeoLite2-Country.mmdb**

If you want to use flags hosted by your website, change the _https://static.heyuri.net/image/flag/_ links to the directory where you host your flags on. There are 4 lines you need to change in total for this, use CTRL+F to find them