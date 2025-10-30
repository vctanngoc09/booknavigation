# 🧭 Cấu hình Navigation Compose trong dự án Android

## 1️⃣ Mở file `libs.versions.toml`

### ➤ Thêm vào `[versions]`
```toml
[versions]
kotlinxSerializationJson = "1.8.1"
navigationCompose = "2.9.0"
```
### ➤ Thêm vào `[libraries]`
```toml
[libraries]
kotlinx-serialization-json = { group = "org.jetbrains.kotlinx", name = "kotlinx-serialization-json", version.ref = "kotlinxSerializationJson" }
androidx-navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "navigationCompose" }
```
### ➤ Thêm vào `[plugins]`
```toml
[plugins]
kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
```
## 2️⃣ Mở file build.gradle (Module: app)

### ➤ Trong khối plugins
```gradle
plugins {
    alias(libs.plugins.kotlin.serialization)
}
```
### ➤ Trong khối dependencies
```gradle
dependencies {
    implementation(libs.kotlinx.serialization.json)
    implementation(libs.androidx.navigation.compose)
}
```







