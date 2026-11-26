# PAM Notes

Aplikasi Flutter: login (email/password + Google), catatan Firestore,
peta flutter_map, cuaca OpenWeather, dan banner AdMob (ID uji).

## Menjalankan
1. `flutter pub get`
2. Hubungkan Firebase: `flutterfire configure --project=<ID_PROJECT>`
3. Isi `WEB_CLIENT_ID` di `lib/services/auth_service.dart`
4. `flutter run --dart-define=OWM_KEY=<API_KEY_OPENWEATHER>`

File rahasia (google-services.json, firebase_options.dart) tidak disertakan.