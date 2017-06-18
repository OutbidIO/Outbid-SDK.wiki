# Setting up your project

## Prequisities

* include google play services ads as a dependency in your project
* Developing for android api 9 and above


## Add outbid.jar to your project libs

[Download](http://www.outbid.io/static/site/mobile_sdk/android/v1_2/outbidSDK.zip) outbid.jar file and add it to your project libs folder.
Make sure you have this line in your app level gradle file:

```js
dependencies {
   compile fileTree(dir: 'libs', include: ['*.jar'])
```

## AndroidManifest.xml:

Add the following permissions under the manifast tag:
```html
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
<uses-permission android:name="android.permission.INTERNET"/>
```

**Optional** If you have Facebook Audience ads in your project - make sure you add this activity under the application tag:

```html
<!-- Facebook audience -->
<activity android:name="com.facebook.ads.AudienceNetworkActivity"
android:configChanges="keyboardHidden|orientation|screenSize" />
```

# Code integration

## sdk initialization

In your first activity onCreate method add this call to initialize the sdk:

```js
OutbidManager.getInstance().init(this, "devId", "appId");
```
**replace "devId" and "appId" with ids you receive from outbid team**

If you display interstitial ads in your app add this line after initialization - this will Cache ads for later use:
```js
OutbidManager.getInstance().loadInterstitial();
```
**you must make this call if you wish to show interstitial ads in your app**

**you only have to call this once**

## Interstitial ads:

Show interstitial:

```js
if(OutbidManager.getInstance().isInterstitialAvailable())
   OutbidManager.getInstance().showInterstitial();
```
**isInterstitialAvailable return true if ad is available for display**


## (Optional) Interstitial callbacks:
```js
OutbidManager.getInstance().setInterstitialAdListener(new OBInterstitialAdListener() {
   @Override
   public void onInterstitialLoaded() {
       // code to be executed when interstitial ad loaded
   }
   @Override
   public void onInterstitialFailedToLoad(int i) {
       // code to be executed when interstitial ad failed to load.
       // call Log.AdErrorCodes.getErrorDesc(i) to get the error desc
   }
   @Override
   public void onInterstitialOpen() {
       // code to be executed when interstitial ad opened
   }
   @Override
   public void onInterstitialClosed() {
       // code to be executed when interstitial ad closed
   }
});
```
## Banner ads:

Show banner:
```js
OutbidManager.getInstance().showBanner(this,OutbidBannerPostition.BOTTOM);
```
notice that the second param indicate what position in the screen to display the banner

In order to specify banner type you can add third param to the call:
```js
OutbidManager.getInstance().showBanner(this, OutbidBannerPostition.BOTTOM, OutbidBannerSizes.BANNER);
```

Hide banner:
```js
OutbidManager.getInstance().hideBanner(this);
```

## (Optional) banner callbacks:
```js
OutbidManager.getInstance().setBannerListener(new OBBannerListener() {
   @Override
   public void onBannerLoaded() {
       // code to be executed when banner loaded and displayed on screen
   }
   @Override
   public void onBannerFailedToLoad(int i) {
       // code to be executed when banner failed to load
       // to get the error desc call AdErrorCodes.getErrorDesc(i)
   }
});
```
## available banner positions:
```js
OutbidBannerPosition.TOP - middle top of the screen
OutbidBannerPosition.TOP_RIGHT - right top of the screen
OutbidBannerPosition.TOP_LEFT - left top of the screen
OutbidBannerPosition.BOTTOM - middle bottom of screen
OutbidBannerPosition.BOTTOM_RIGHT - right bottom of screen
OutbidBannerPosition.BOTTOM_LEFT - left bottom of screen
```

## Obtaining a Banner view and placing it in a layout xml:

First - define a container for the banner in your layout xml file
For example in order to display banner on bottom of the screen add this to your activity layout file:

```js
<LinearLayout
android:id="@+id/banner_container"
android:layout_width="match_parent"
android:layout_height="wrap_content"
android:layout_alignParentBottom="true"
android:orientation="vertical"/>
```

Second - obtain a banner view and an ad request instance:
```js
PublisherAdView banner = OutbidManager.getInstance().getBanner(this, OutbidBannerSizes.BANNER);
PublisherAdRequest adRequest = OutbidManager.getInstance().getAdRequest();
```

Third - load the banner and add it to your layout: 
```js
LinearLayout adContainer = (LinearLayout) findViewById(R.id.banner_container);
// Add the ad view to your activity layout
adContainer.addView(banner );
// Request an ad
banner.loadAd(adRequest);
```

## Monitor outbid flow:

You can filter the log cat with “outbid” tag in order to monitor for sdk integration status and possible errors.