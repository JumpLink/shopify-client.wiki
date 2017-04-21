# Shopify Apps with Angular
This librarie makes use of [Embedded App SDK](https://help.shopify.com/api/sdks/shopify-apps/embedded-app-sdk), it is important that the [`ShopifyApp.init(config)`](https://help.shopify.com/api/sdks/shopify-apps/embedded-app-sdk/methods#shopifyapp-init-config) function from this sdk is called before jQuery or Angular is bootstraped: 
> ShopifyApp.init(config)
> Should be called immediately after the script file has loaded, as early as possible on the page (not in a jQuery.ready() or something). It will initialize data values, add postMessage listeners, check that the app is embedded in an iframe, and setup our initializers.

This is the reason why we use our lib already insite the main.ts, this makes it possible to call `ShopifyApp.init` (used in `client.initShopify`) before wie call `bootstrapModule` to bootstrap Angular:


```typescript
import { shopify } from '../custom_modules/shopify-client/shopifyEASDK';
import { enableProdMode } from '@angular/core';
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';

import { AppModule } from './app/app.module';
import { environment } from './environments/environment';

import { ShopifyClient, ShopifyClientConfig } from '../custom_modules/shopify-client/shopify-client';

declare let window: any;
declare let ShopifyApp: shopify.EASDK;

let client = new ShopifyClient(window.config, window.config.microservice.api.baseUrl, window.config.microservice.auth.baseUrl);
let query = client.getQueryParams(document.location.search);

let bootstrapModule = (inIframe) => {
  console.log('bootstrapModule');
  platformBrowserDynamic([
    { provide: 'client', useValue: client },
    { provide: 'sdk', useValue: ShopifyApp },
    { provide: 'config', useValue: window.config },
    { provide: 'inIframe', useValue: inIframe }
  ]).bootstrapModule(AppModule);
};

if (environment.production) {
  enableProdMode();
}

if (query.protocol) {
    client.config.shopify.protocol = query.protocol;
}

if (query.shop) {
  client.setShop(query.shop);

  client.initShopify( client.config.shopify.protocol, client.config.shopify.shop, client.config.shopify.shopName)
  .then((initApiRes) => {
    ShopifyApp.Bar.initialize({
      icon: '/assets/images/icon.svg',
    });
    bootstrapModule(true);
  })
  .catch((error) => {
    console.error(new Error(error));
  });
  
} else  {
  console.error('No Shopify found, please open this site in Shopify, not directly!');
  bootstrapModule(false);
}
```

# TODO
* Database Adapter to make it possible to use another Database instead of Firebase Realtime Database
* Remove Callbacks, just use Promises
* More Dokumentation