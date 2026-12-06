# Jarvis Android app builder. Upload this file to .github/workflows/ in a GitHub repo.
name: Build Jarvis APK

on:
  push:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Create the Android project
        run: |
          set -e
          mkdir -p src
          cd src
          mkdir -p app/src/main/java/com/dhanush/jarvis app/src/main/res/values app/src/main/res/mipmap-xxhdpi
          cat > settings.gradle.kts <<'JARVIS_EOF'
          pluginManagement {
              repositories {
                  google()
                  mavenCentral()
                  gradlePluginPortal()
              }
          }
          dependencyResolutionManagement {
              repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
              repositories {
                  google()
                  mavenCentral()
              }
          }
          rootProject.name = "Jarvis"
          include(":app")
          JARVIS_EOF
          cat > build.gradle.kts <<'JARVIS_EOF'
          plugins {
              id("com.android.application") version "8.5.2" apply false
              id("org.jetbrains.kotlin.android") version "1.9.24" apply false
          }
          JARVIS_EOF
          cat > gradle.properties <<'JARVIS_EOF'
          org.gradle.jvmargs=-Xmx2g -Dfile.encoding=UTF-8
          android.useAndroidX=true
          kotlin.code.style=official
          JARVIS_EOF
          cat > app/build.gradle.kts <<'JARVIS_EOF'
          plugins {
              id("com.android.application")
              id("org.jetbrains.kotlin.android")
          }

          android {
              namespace = "com.dhanush.jarvis"
              compileSdk = 34

              defaultConfig {
                  applicationId = "com.dhanush.jarvis"
                  minSdk = 26
                  targetSdk = 34
                  versionCode = 1
                  versionName = "1.0"
              }
              buildTypes {
                  release { isMinifyEnabled = false }
              }
              compileOptions {
                  sourceCompatibility = JavaVersion.VERSION_17
                  targetCompatibility = JavaVersion.VERSION_17
              }
              kotlinOptions { jvmTarget = "17" }
          }

          dependencies {
              implementation("androidx.webkit:webkit:1.11.0")
          }
          JARVIS_EOF
          cat > app/src/main/AndroidManifest.xml <<'JARVIS_EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">

              <uses-permission android:name="android.permission.INTERNET" />
              <uses-permission android:name="android.permission.RECORD_AUDIO" />
              <uses-permission android:name="android.permission.CAMERA" />
              <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MICROPHONE" />
              <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
              <uses-permission android:name="android.permission.USE_FULL_SCREEN_INTENT" />
              <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
              <uses-permission android:name="android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS" />
              <uses-permission android:name="android.permission.WAKE_LOCK" />
              <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
              <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

              <uses-feature android:name="android.hardware.camera" android:required="false" />
              <uses-feature android:name="android.hardware.microphone" android:required="false" />

              <queries>
                  <intent>
                      <action android:name="android.speech.RecognitionService" />
                  </intent>
              </queries>

              <application
                  android:allowBackup="true"
                  android:icon="@mipmap/ic_launcher"
                  android:label="@string/app_name"
                  android:usesCleartextTraffic="true"
                  android:theme="@android:style/Theme.DeviceDefault.NoActionBar">

                  <activity
                      android:name=".MainActivity"
                      android:exported="true"
                      android:launchMode="singleTask"
                      android:showWhenLocked="true"
                      android:turnScreenOn="true"
                      android:windowSoftInputMode="adjustResize"
                      android:configChanges="orientation|screenSize|keyboardHidden|smallestScreenSize|screenLayout|uiMode">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>

                  <service
                      android:name=".WakeService"
                      android:exported="false"
                      android:foregroundServiceType="microphone" />
              </application>
          </manifest>
          JARVIS_EOF
          cat > app/src/main/res/values/strings.xml <<'JARVIS_EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <resources>
              <string name="app_name">Jarvis</string>
          </resources>
          JARVIS_EOF
          cat > app/src/main/java/com/dhanush/jarvis/Polyfill.kt <<'JARVIS_EOF'
          package com.dhanush.jarvis

          /**
           * JavaScript injected before the Jarvis page loads. Android's WebView has no Web Speech API,
           * so this makes the page's speech recognition and speech synthesis use the phone's native engines.
           */
          const val POLYFILL = """
          (function(){
          if(window.__jn)return;window.__jn=1;var N=window.JarvisNative;if(!N)return;
          var cur=null;
          function SR(){this.lang='en-US';this.interimResults=false;this.continuous=false;this.maxAlternatives=1;this.onstart=null;this.onresult=null;this.onerror=null;this.onend=null}
          SR.prototype.start=function(){cur=this;N.srStart(this.lang||'en-US',!!this.interimResults)};
          SR.prototype.stop=function(){N.srStop()};
          SR.prototype.abort=function(){var o=cur;N.srAbort();cur=null;if(o&&o.onend)setTimeout(function(){o.onend()},0)};
          window.SpeechRecognition=SR;window.webkitSpeechRecognition=SR;
          window.__jnSR=function(t,d){var r=cur;if(!r)return;
           if(t==='start'){if(r.onstart)r.onstart()}
           else if(t==='result'||t==='interim'){var a=[{transcript:d,confidence:0.9}];a.isFinal=(t==='result');if(r.onresult)r.onresult({resultIndex:0,results:[a]})}
           else if(t==='error'){if(r.onerror)r.onerror({error:d})}
           else if(t==='end'){cur=null;if(r.onend)r.onend()}};
          var cu=null,tid=0;
          function U(t){this.text=t;this.rate=1;this.pitch=1;this.volume=1;this.lang='';this.voice=null;this.onend=null;this.onerror=null;this.onstart=null}
          var SS={speaking:false,pending:false,paused:false,onvoiceschanged:null,
           getVoices:function(){return[]},
           cancel:function(){var u=cu;cu=null;SS.speaking=false;N.ttsStop();if(u&&u.onend)setTimeout(function(){u.onend()},0)},
           speak:function(u){cu=u;u.__id='u'+(++tid);SS.speaking=true;N.ttsSpeak(String(u.text),+u.rate||1,+u.pitch||1,u.lang||(u.voice&&u.voice.lang)||'',u.__id)},
           pause:function(){},resume:function(){},addEventListener:function(){},removeEventListener:function(){}};
          window.SpeechSynthesisUtterance=U;
          try{Object.defineProperty(window,'speechSynthesis',{value:SS,configurable:true,writable:true})}catch(e){window.speechSynthesis=SS}
          window.__jnTTS=function(ev,id){var u=cu;if(!u||u.__id!==id)return;
           if(ev==='start'){if(u.onstart)u.onstart()}
           else{cu=null;SS.speaking=false;var f=(ev==='end')?u.onend:u.onerror;if(f)f()}};
          })();
          """
          JARVIS_EOF
          cat > app/src/main/java/com/dhanush/jarvis/MainActivity.kt <<'JARVIS_EOF'
          package com.dhanush.jarvis

          import android.Manifest
          import android.annotation.SuppressLint
          import android.app.Activity
          import android.app.AlertDialog
          import android.app.NotificationManager
          import android.content.Context
          import android.content.Intent
          import android.content.pm.PackageManager
          import android.graphics.Bitmap
          import android.net.Uri
          import android.os.Build
          import android.os.Bundle
          import android.os.Handler
          import android.os.Looper
          import android.os.PowerManager
          import android.provider.Settings
          import android.speech.RecognitionListener
          import android.speech.RecognizerIntent
          import android.speech.SpeechRecognizer
          import android.speech.tts.TextToSpeech
          import android.speech.tts.UtteranceProgressListener
          import android.webkit.GeolocationPermissions
          import android.webkit.JavascriptInterface
          import android.webkit.PermissionRequest
          import android.webkit.ValueCallback
          import android.webkit.WebChromeClient
          import android.webkit.WebResourceRequest
          import android.webkit.WebSettings
          import android.webkit.WebView
          import android.webkit.WebViewClient
          import androidx.webkit.WebViewCompat
          import androidx.webkit.WebViewFeature
          import org.json.JSONObject
          import java.util.Locale

          class MainActivity : Activity() {

              companion object {
                  const val HOST = "gamerdhanush915-sys.github.io"
                  const val SITE = "https://gamerdhanush915-sys.github.io/JARVIS-/"
              }

              private lateinit var web: WebView
              private var sr: SpeechRecognizer? = null
              private var tts: TextToSpeech? = null
              private var ttsReady = false
              private var fileCb: ValueCallback<Array<Uri>>? = null
              private var pendingWake: String? = null
              private var pageReady = false
              private val main = Handler(Looper.getMainLooper())

              override fun onCreate(savedInstanceState: Bundle?) {
                  super.onCreate(savedInstanceState)
                  if (Build.VERSION.SDK_INT >= 27) {
                      setShowWhenLocked(true)
                      setTurnScreenOn(true)
                  }
                  web = WebView(this)
                  setContentView(web)
                  initWeb()
                  initTts()
                  handleIntent(intent)
                  web.loadUrl(SITE)
                  askPerms()
              }

              override fun onNewIntent(intent: Intent) {
                  super.onNewIntent(intent)
                  setIntent(intent)
                  handleIntent(intent)
              }

              private fun handleIntent(i: Intent?) {
                  if (i != null && i.hasExtra("wake")) {
                      pendingWake = i.getStringExtra("wake") ?: ""
                      (getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager).cancel(2)
                      flushWake()
                  }
              }

              private fun flushWake() {
                  val t = pendingWake
                  if (pageReady && t != null) {
                      pendingWake = null
                      js("window.jarvisWake&&window.jarvisWake(" + JSONObject.quote(t) + ")")
                  }
              }

              override fun onStart() {
                  super.onStart()
                  WakeService.visible(true)
              }

              override fun onStop() {
                  super.onStop()
                  abortSr()
                  tts?.stop()
                  WakeService.visible(false)
              }

              override fun onDestroy() {
                  abortSr()
                  tts?.shutdown()
                  super.onDestroy()
              }

              @Deprecated("Deprecated in Java")
              override fun onBackPressed() {
                  if (web.canGoBack()) web.goBack() else super.onBackPressed()
              }

              // ---------- WebView ----------

              @SuppressLint("SetJavaScriptEnabled")
              private fun initWeb() {
                  val s = web.settings
                  s.javaScriptEnabled = true
                  s.domStorageEnabled = true
                  s.mediaPlaybackRequiresUserGesture = false
                  s.mixedContentMode = WebSettings.MIXED_CONTENT_ALWAYS_ALLOW
                  s.setGeolocationEnabled(true)
                  s.userAgentString = s.userAgentString + " JarvisApp/1.0"
                  web.addJavascriptInterface(Bridge(), "JarvisNative")

                  val docStart = WebViewFeature.isFeatureSupported(WebViewFeature.DOCUMENT_START_SCRIPT)
                  if (docStart) {
                      WebViewCompat.addDocumentStartJavaScript(web, POLYFILL, setOf("https://$HOST"))
                  }

                  web.webViewClient = object : WebViewClient() {
                      override fun shouldOverrideUrlLoading(view: WebView, request: WebResourceRequest): Boolean {
                          val u = request.url
                          val ours = u.scheme == "https" && u.host == HOST && (u.path ?: "").startsWith("/JARVIS-")
                          if (ours) return false
                          try {
                              startActivity(Intent(Intent.ACTION_VIEW, u).addCategory(Intent.CATEGORY_BROWSABLE))
                          } catch (e: Exception) {
                          }
                          return true
                      }

                      override fun onPageStarted(view: WebView, url: String?, favicon: Bitmap?) {
                          pageReady = false
                          if (!docStart) view.evaluateJavascript(POLYFILL, null)
                      }

                      override fun onPageFinished(view: WebView, url: String?) {
                          pageReady = true
                          flushWake()
                      }
                  }

                  web.webChromeClient = object : WebChromeClient() {
                      override fun onPermissionRequest(request: PermissionRequest) {
                          runOnUiThread { request.grant(request.resources) }
                      }

                      override fun onGeolocationPermissionsShowPrompt(
                          origin: String,
                          callback: GeolocationPermissions.Callback
                      ) {
                          callback.invoke(origin, true, false)
                      }

                      override fun onShowFileChooser(
                          webView: WebView,
                          filePathCallback: ValueCallback<Array<Uri>>,
                          fileChooserParams: WebChromeClient.FileChooserParams
                      ): Boolean {
                          fileCb?.onReceiveValue(null)
                          fileCb = filePathCallback
                          return try {
                              startActivityForResult(fileChooserParams.createIntent(), 77)
                              true
                          } catch (e: Exception) {
                              fileCb = null
                              false
                          }
                      }
                  }
              }

              private fun js(code: String) {
                  runOnUiThread { web.evaluateJavascript(code, null) }
              }

              // ---------- Speech recognition (used by the page through the polyfill) ----------

              private fun startSr(lang: String, interim: Boolean) {
                  abortSr()
                  if (checkSelfPermission(Manifest.permission.RECORD_AUDIO) != PackageManager.PERMISSION_GRANTED ||
                      !SpeechRecognizer.isRecognitionAvailable(this)
                  ) {
                      js("window.__jnSR('error','not-allowed');window.__jnSR('end','')")
                      return
                  }
                  val r = SpeechRecognizer.createSpeechRecognizer(this)
                  sr = r
                  r.setRecognitionListener(object : RecognitionListener {
                      override fun onReadyForSpeech(params: Bundle?) { js("window.__jnSR('start','')") }
                      override fun onBeginningOfSpeech() {}
                      override fun onRmsChanged(rmsdB: Float) {}
                      override fun onBufferReceived(buffer: ByteArray?) {}
                      override fun onEndOfSpeech() {}
                      override fun onEvent(eventType: Int, params: Bundle?) {}

                      override fun onError(error: Int) {
                          val name = when (error) {
                              SpeechRecognizer.ERROR_NO_MATCH, SpeechRecognizer.ERROR_SPEECH_TIMEOUT -> "no-speech"
                              SpeechRecognizer.ERROR_INSUFFICIENT_PERMISSIONS -> "not-allowed"
                              SpeechRecognizer.ERROR_NETWORK, SpeechRecognizer.ERROR_NETWORK_TIMEOUT -> "network"
                              else -> "aborted"
                          }
                          js("window.__jnSR('error'," + JSONObject.quote(name) + ");window.__jnSR('end','')")
                          main.post { if (sr === r) abortSr() }
                      }

                      override fun onResults(results: Bundle?) {
                          val list = results?.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION)
                          val text = if (list != null && list.isNotEmpty()) list[0] else ""
                          js("window.__jnSR('result'," + JSONObject.quote(text) + ");window.__jnSR('end','')")
                          main.post { if (sr === r) abortSr() }
                      }

                      override fun onPartialResults(partialResults: Bundle?) {
                          if (!interim) return
                          val list = partialResults?.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION)
                          val text = if (list != null && list.isNotEmpty()) list[0] else ""
                          if (text.isNotEmpty()) js("window.__jnSR('interim'," + JSONObject.quote(text) + ")")
                      }
                  })
                  val i = Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH)
                  i.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM)
                  i.putExtra(RecognizerIntent.EXTRA_LANGUAGE, lang)
                  i.putExtra(RecognizerIntent.EXTRA_PARTIAL_RESULTS, interim)
                  i.putExtra(RecognizerIntent.EXTRA_MAX_RESULTS, 1)
                  i.putExtra(RecognizerIntent.EXTRA_CALLING_PACKAGE, packageName)
                  r.startListening(i)
              }

              private fun abortSr() {
                  val r = sr
                  sr = null
                  if (r != null) {
                      try {
                          r.cancel()
                          r.destroy()
                      } catch (e: Exception) {
                      }
                  }
              }

              // ---------- Text to speech ----------

              private fun initTts() {
                  tts = TextToSpeech(this) { status ->
               
