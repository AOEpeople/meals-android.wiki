# Restoring the WebView

The WebView should be persisted when the activity is closed so that its state (URL, DOM state, scroll position, ...) can be restored if the activity gets destroyed while being in the background.

However, the app must not run its usual page check in the resulting onPageFinished(). For example: The LoginActivity is shown where the user enters his credentials and logs in. Meanwhile the WebActivity had been destroyed in the background so it's recreated and the WebView restored. The restored page is invalid (which is why the LoginActivity had been shown in the first place). If the page check run immediately after restoring the invalid page, the LoginActivity would be shown again - although the user might have entered valid credentials this time.

To address the problem, the WebActivity sets a flag when it starts restoring the WebView. Like that, it can recognize in the following onPageFinished() call that it just finished restoring the WebView. It will then clear the flag so that the next call of onPageFinished() will proceed with the page check as usual.

In most cases the WebActivity will stay alive in the background, onRestoreInstanceState() will never be called, and the flag won't be used.


