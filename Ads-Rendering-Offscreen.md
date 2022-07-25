A known issue with the Adnuntius Android SDK is if you call loadAd on an AdnuntiusWebView which is not currently visible within the viewport, the ad will render and generate viewable and visible events.

This happens because the content within the WkWebView can only know if it is visible within the WkWebView, not whether the WkWebView itself is visible. So if the ad is visible within the WkWebView but the WkWebView is off-screen within the app, the ad registers a visible and/or viewable event.

We are considering ways we might make this better supported in the SDK itself, but at the moment this is something you will need to handle yourself.  One option is implementing a `OnScrollChangedListener` on a scrollview which has your AdnuntiusWebView(s) and not calling loadAd until the webview intersects with the visible scrollview:

```
this.scrollView.getViewTreeObserver().addOnScrollChangedListener(new ViewTreeObserver.OnScrollChangedListener() {
            @Override
            public void onScrollChanged() {
                Rect bounds = new Rect();
                adView.getDrawingRect(bounds);

                Rect scrollBounds = new Rect();
                scrollView.getDrawingRect(scrollBounds);

                if(Rect.intersects(scrollBounds, bounds)) {
                    scrollView.getViewTreeObserver().removeOnScrollChangedListener(this);
                    
                    AdRequest request = new AdRequest("000000000006f450")
                            .addKeyValue("version", "4.3");
                    adView2.loadAd(request, info -> {});
                }
            }
        });
```

This has some limitations, in order for the intersection to work correctly, the webview has to take up some space.  This can be achieved by calling the `loadBlankPage()` method on the web view when first loading the ad into the view.

We welcome PR for the Android and iOS SDKs which might improve support for this, currently we have no solution.