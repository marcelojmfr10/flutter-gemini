# gemini_app

Chat y generación de imágenes con Gemini a través de un backend propio.

## Stack

- Flutter
- Dart SDK ^3.13.5
- Riverpod 3.4.3
- go_router 18.0.2
- Dio 5.11.1
- flutter_chat_ui 1.6.15
- flutter_dotenv 6.0.1

## Arquitectura

- UI → provider Riverpod → `GeminiImpl` (Dio, con streaming) → backend (`Nest/Gemini/gemini-backend`).
- Chat con `flutter_chat_ui`.

### Estructura

| Ruta | Contenido |
|---|---|
| `lib/config/` | Cliente Gemini (`gemini_impl.dart`), router, tema, helpers |
| `lib/presentation/providers/` | chat, imagen, usuarios |
| `lib/presentation/screens/` | prompt básico, chat con contexto, playground de imágenes |
| `lib/presentation/widgets/` | Entrada de chat, historial |

## Puesta en marcha

```bash
cp .env.template .env   # completar valores
flutter pub get
dart run build_runner build
flutter run
```

### Variables de entorno

Definidas a partir de `.env.template`:

- `ENDPOINT_API`

## Scripts

| Comando | Uso |
|---|---|
| `flutter pub get` | Instalar dependencias |
| `flutter run` | Ejecutar |
| `flutter analyze` | Lint |
| `dart format .` | Formato |
| `dart run build_runner build --delete-conflicting-outputs` | Generar código |
| `flutter build apk` | Build Android |

## Notas

- `.env` es asset obligatorio (`ENDPOINT_API`).
