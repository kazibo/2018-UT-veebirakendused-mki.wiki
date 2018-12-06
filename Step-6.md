Task | Stage | Points
------- | ------- | --------
Optimization | 6. | 6**p**
  | **Total** | **6p**

**Control points table**

Task | Points
------- | --------
(X)HTML kehtivus | 2**p**
CSS kehtivus | 2**p**
Kujundus, sisu ja loogika on eraldatud | 1**p**
Vastavus WCAG 2.0 standardile | 1**p**
Veebilehitsejate tugi | 1**p**
Aknasuuruste tugi | 1**p**
Heade praktikate järgimine | 3**p**
                          **Total** | **11p**

## Optimization
- Use video formats for animated content - gif replaced with webm
- Properly size images - webm resized
- Serve static assets with an efficient cache policy - caching enabled (with .htaccess)
- Minimized critical requests depth (merged some .js and .css files into one)
- Minimized javascript execution time (.js files with according to them .php files used for statistics were overwritten to execute faster)
- Result: Improved from 55% to 88% ([Pagespeed](https://developers.google.com/speed/pagespeed/insights/?hl=en&url=http%3A%2F%2Fnelichan.tk%2F))