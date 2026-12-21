name: Build Overlay APK

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Install NDK and CMake
        run: |
          sdkmanager "platforms;android-34" "build-tools;34.0.0" "ndk;26.1.10909125" "cmake;3.22.1"

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: 8.7

      - name: Generate project files
        run: |
          mkdir -p app/src/main/java/com/example/overlay
          mkdir -p app/src/main/cpp

          cat << 'EOF' > settings.gradle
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
          rootProject.name = "OverlayDemo"
          include ':app'
          EOF

          cat << 'EOF' > build.gradle
          plugins {
              id 'com.android.application' version '8.2.2' apply false
          }
          EOF

          cat << 'EOF' > gradle.properties
          org.gradle.jvmargs=-Xmx2048m
          android.useAndroidX=true
          EOF

          cat << 'EOF' > app/build.gradle
          plugins {
              id 'com.android.application'
          }
          android {
              namespace 'com.example.overlay'
              compileSdk 34
              defaultConfig {
                  applicationId "com.example.overlay"
                  minSdk 24
                  targetSdk 34
                  versionCode 1
                  versionName "1.0"
                  externalNativeBuild {
                      cmake {
                          cppFlags ""
                      }
                  }
              }
              externalNativeBuild {
                  cmake {
                      path "src/main/cpp/CMakeLists.txt"
                      version "3.22.1"
                  }
              }
              buildTypes {
                  release {
                      minifyEnabled false
                  }
              }
          }
          EOF

          cat << 'EOF' > app/src/main/AndroidManifest.xml
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>
              <application android:label="OverlayDemo" android:theme="@android:style/Theme.DeviceDefault">
                  <activity android:name=".MainActivity" android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN"/>
                          <category android:name="android.intent.category.LAUNCHER"/>
                      </intent-filter>
                  </activity>
                  <service android:name=".OverlayService" android:exported="false"/>
              </application>
          </manifest>
          EOF

          cat << 'EOF' > app/src/main/java/com/example/overlay/MainActivity.java
          package com.example.overlay;

          import android.app.Activity;
          import android.content.Intent;
          import android.net.Uri;
          import android.os.Bundle;
          import android.provider.Settings;
          import android.widget.Button;

          public class MainActivity extends Activity {
              @Override protected void onCreate(Bundle b) {
                  super.onCreate(b);
                  Button btn = new Button(this);
                  btn.setText("Start Overlay");
                  btn.setOnClickListener(v -> {
                      if (!Settings.canDrawOverlays(this)) {
                          startActivity(new Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
                                  Uri.parse("package:" + getPackageName())));
                      } else {
                          startService(new Intent(this, OverlayService.class));
                          finish();
                      }
                  });
                  setContentView(btn);
              }
          }
          EOF

          cat << 'EOF' > app/src/main/java/com/example/overlay/OverlayService.java
          package com.example.overlay;

          import android.app.Service;
          import android.content.Intent;
          import android.graphics.PixelFormat;
          import android.os.IBinder;
          import android.view.Gravity;
          import android.view.MotionEvent;
          import android.view.SurfaceHolder;
          import android.view.SurfaceView;
          import android.view.WindowManager;

          public class OverlayService extends Service {
              static { System.loadLibrary("overlay"); }

              private WindowManager wm;
              private SurfaceView view;

              private native void nativeInit(SurfaceHolder holder);
              private native void nativeResize(int w, int h);
              private native void nativeDestroy();
              private native boolean nativeTouch(int action, float x, float y);

              @Override public void onCreate() {
                  super.onCreate();
                  wm = (WindowManager) getSystemService(WINDOW_SERVICE);
                  view = new SurfaceView(this);

                  WindowManager.LayoutParams lp = new WindowManager.LayoutParams(
                          900, 1300,
                          WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY,
                          WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE,
                          PixelFormat.TRANSLUCENT);
                  lp.gravity = Gravity.TOP | Gravity.START;
                  lp.x = 80; lp.y = 200;

                  view.getHolder().addCallback(new SurfaceHolder.Callback() {
                      @Override public void surfaceCreated(SurfaceHolder h) { nativeInit(h); }
                      @Override public void surfaceChanged(SurfaceHolder h, int f, int w, int hh) { nativeResize(w, hh); }
                      @Override public void surfaceDestroyed(SurfaceHolder h) { nativeDestroy(); }
                  });

                  view.setOnTouchListener((v, e) -> {
                      if (e.getAction() == MotionEvent.ACTION_DOWN ||
                          e.getAction() == MotionEvent.ACTION_MOVE ||
                          e.getAction() == MotionEvent.ACTION_UP) {
                          nativeTouch(e.getAction(), e.getX(), e.getY());
                          return true;
                      }
                      return false;
                  });

                  wm.addView(view, lp);
              }

              @Override public void onDestroy() {
                  if (view != null) wm.removeView(view);
                  super.onDestroy();
              }

              @Override public IBinder onBind(Intent i) { return null; }
          }
          EOF

          cat << 'EOF' > app/src/main/cpp/CMakeLists.txt
          cmake_minimum_required(VERSION 3.18)
          project(overlay CXX)
          set(CMAKE_CXX_STANDARD 17)
          add_library(overlay SHARED overlay.cpp)
          set(IMGUI_DIR ${CMAKE_SOURCE_DIR}/imgui)
          target_include_directories(overlay PRIVATE ${IMGUI_DIR} ${IMGUI_DIR}/backends)
          target_sources(overlay PRIVATE
              ${IMGUI_DIR}/imgui.cpp
              ${IMGUI_DIR}/imgui_draw.cpp
              ${IMGUI_DIR}/imgui_tables.cpp
              ${IMGUI_DIR}/imgui_widgets.cpp
              ${IMGUI_DIR}/backends/imgui_impl_opengl3.cpp
          )
          target_link_libraries(overlay android log EGL GLESv3)
          EOF

          cat << 'EOF' > app/src/main/cpp/overlay.cpp
          #include <jni.h>
          #include <android/native_window.h>
          #include <android/native_window_jni.h>
          #include <EGL/egl.h>
          #include <GLES3/gl3.h>
          #include <thread>
          #include <atomic>
          #include <mutex>
          #include <chrono>
          #include "imgui.h"
          #include "backends/imgui_impl_opengl3.h"

          static ANativeWindow* g_window = nullptr;
          static EGLDisplay g_display = EGL_NO_DISPLAY;
          static EGLSurface g_surface = EGL_NO_SURFACE;
          static EGLContext g_context = EGL_NO_CONTEXT;
          static std::atomic<bool> g_running{false};
          static std::thread g_thread;
          static std::mutex g_mutex;
          static float g_mx = 0, g_my = 0;
          static bool g_down = false, g_dirty = false;
          static int g_w = 900, g_h = 1300;

          struct Cfg {
              bool aim_enable = false;
              float fov = 15.0f;
              float smooth = 8.0f;
              bool esp_box = true, esp_hp = true, esp_name = false;
          } cfg;

          static void draw_ui() {
              ImGui::SetNextWindowPos(ImVec2(0, 0), ImGuiCond_Always);
              ImGui::SetNextWindowSize(ImVec2((float)g_w, (float)g_h), ImGuiCond_Always);
              ImGui::Begin("NUARV7", nullptr,
                  ImGuiWindowFlags_NoResize | ImGuiWindowFlags_NoCollapse |
                  ImGuiWindowFlags_NoTitleBar | ImGuiWindowFlags_NoMove);
              ImGui::TextColored(ImVec4(0.55f,0.36f,0.96f,1), "NUARV7");
              ImGui::Separator();
              ImGui::Text("AIMBOT");
              ImGui::Checkbox("Enable Aimbot", &cfg.aim_enable);
              ImGui::SliderFloat("FOV", &cfg.fov, 1.0f, 90.0f, "%.0f");
              ImGui::SliderFloat("Smooth", &cfg.smooth, 1.0f, 20.0f, "%.1f");
              ImGui::Separator();
              ImGui::Text("ESP");
              ImGui::Checkbox("Box", &cfg.esp_box);
              ImGui::Checkbox("HP Bar", &cfg.esp_hp);
              ImGui::Checkbox("Name", &cfg.esp_name);
              ImGui::End();
          }

          static bool init_egl(ANativeWindow* win) {
              g_display = eglGetDisplay(EGL_DEFAULT_DISPLAY);
              eglInitialize(g_display, nullptr, nullptr);
              const EGLint attribs[] = {
                  EGL_RENDERABLE_TYPE, EGL_OPENGL_ES3_BIT,
                  EGL_SURFACE_TYPE, EGL_WINDOW_BIT,
                  EGL_RED_SIZE, 8, EGL_GREEN_SIZE, 8, EGL_BLUE_SIZE, 8, EGL_ALPHA_SIZE, 8, EGL_NONE
              };
              EGLConfig config; EGLint num = 0;
              eglChooseConfig(g_display, attribs, &config, 1, &num);
              if (num == 0) return false;
              g_surface = eglCreateWindowSurface(g_display, config, win, nullptr);
              const EGLint ctx_attribs[] = { EGL_CONTEXT_CLIENT_VERSION, 3, EGL_NONE };
              g_context = eglCreateContext(g_display, config, EGL_NO_CONTEXT, ctx_attribs);
              return eglMakeCurrent(g_display, g_surface, g_surface, g_context);
          }

          static void render_loop() {
              if (!init_egl(g_window)) return;
              IMGUI_CHECKVERSION();
              ImGui::CreateContext();
              ImGuiIO& io = ImGui::GetIO();
              io.IniFilename = nullptr;
              ImGui::StyleColorsDark();
              ImGui_ImplOpenGL3_Init("#version 300 es");
              auto last = std::chrono::steady_clock::now();
              while (g_running) {
                  auto now = std::chrono::steady_clock::now();
                  float dt = std::chrono::duration<float>(now - last).count();
                  last = now;
                  int w = g_w, h = g_h;
                  glViewport(0, 0, w, h);
                  glClearColor(0, 0, 0, 0);
                  glClear(GL_COLOR_BUFFER_BIT);
                  {
                      std::lock_guard<std::mutex> lk(g_mutex);
                      if (g_dirty) {
                          io.AddMousePosEvent(g_mx, g_my);
                          io.AddMouseButtonEvent(0, g_down);
                          g_dirty = false;
                      }
                  }
                  io.DisplaySize = ImVec2((float)w, (float)h);
                  io.DeltaTime = dt;
                  ImGui_ImplOpenGL3_NewFrame();
                  ImGui::NewFrame();
                  draw_ui();
                  ImGui::Render();
                  ImGui_ImplOpenGL3_RenderDrawData(ImGui::GetDrawData());
                  eglSwapBuffers(g_display, g_surface);
                  std::this_thread::sleep_for(std::chrono::milliseconds(16));
              }
              ImGui_ImplOpenGL3_Shutdown();
              ImGui::DestroyContext();
              eglMakeCurrent(g_display, EGL_NO_SURFACE, EGL_NO_SURFACE, EGL_NO_CONTEXT);
              eglDestroyContext(g_display, g_context);
              eglDestroySurface(g_display, g_surface);
              eglTerminate(g_display);
          }

          extern "C" JNIEXPORT void JNICALL
          Java_com_example_overlay_OverlayService_nativeInit(JNIEnv* env, jobject, jobject holder) {
              jclass cls = env->GetObjectClass(holder);
              jmethodID getSurface = env->GetMethodID(cls, "getSurface", "()Landroid/view/Surface;");
              jobject surface = env->CallObjectMethod(holder, getSurface);
              g_window = ANativeWindow_fromSurface(env, surface);
              g_running = true;
              g_thread = std::thread(render_loop);
          }

          extern "C" JNIEXPORT void JNICALL
          Java_com_example_overlay_OverlayService_nativeResize(JNIEnv*, jobject, jint w, jint h) {
              g_w = w; g_h = h;
          }

          extern "C" JNIEXPORT void JNICALL
          Java_com_example_overlay_OverlayService_nativeDestroy(JNIEnv*, jobject) {
              g_running = false;
              if (g_thread.joinable()) g_thread.join();
              if (g_window) { ANativeWindow_release(g_window); g_window = nullptr; }
          }

          extern "C" JNIEXPORT jboolean JNICALL
          Java_com_example_overlay_OverlayService_nativeTouch(JNIEnv*, jobject, jint action, jfloat x, jfloat y) {
              std::lock_guard<std::mutex> lk(g_mutex);
              g_mx = x; g_my = y;
              if (action == 0) g_down = true;
              else if (action == 1) g_down = false;
              g_dirty = true;
              return JNI_TRUE;
          }
          EOF

          git clone --depth 1 --branch v1.91.5 https://github.com/ocornut/imgui.git app/src/main/cpp/imgui

      - name: Build APK
        run: gradle assembleDebug --no-daemon

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: OverlayDemo-debug
          path: app/build/outputs/apk/debug/*.apk
