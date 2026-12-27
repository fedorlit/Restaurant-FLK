<h1 align="center">Restaurant FLK</h1>

<p align="center">App de pedidos para un restaurante: catálogo, carrito, perfil y panel de administración, con Firebase como backend.</p>

<p align="center">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white">
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white">
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black">
  <img alt="Koin" src="https://img.shields.io/badge/Koin-F4A100?style=for-the-badge&logoColor=white">
  <img alt="MVVM" src="https://img.shields.io/badge/MVVM-FF6F00?style=for-the-badge&logoColor=white">
</p>

## Capturas

| Bienvenida | Inicio de sesión | Menú |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/09549665-949d-45a2-a695-961022b27463" width="230" alt="Bienvenida"> | <img src="https://github.com/user-attachments/assets/b74fd954-5936-43a6-b285-a20ed4b26526" width="230" alt="Inicio de sesión"> | <img src="https://github.com/user-attachments/assets/d2a85a22-e3f7-4dc0-9907-81e570ffb183" width="230" alt="Menú"> |

| Productos | Detalle | Categorías |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/4d30aa5a-0307-4bdc-b136-9d738767417d" width="230" alt="Productos"> | <img src="https://github.com/user-attachments/assets/c20aeaab-d278-4e87-86b2-ab39374f8473" width="230" alt="Detalle"> | <img src="https://github.com/user-attachments/assets/c1535ae4-3176-494a-a06c-2aa2c6edf93a" width="230" alt="Categorías"> |

| Recomendaciones | Carrito | Pago |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/3886e7d4-1507-429a-94d6-e3d442824693" width="230" alt="Recomendaciones"> | <img src="https://github.com/user-attachments/assets/4f87dc06-b1bc-4321-8be5-828b05719491" width="230" alt="Carrito"> | <img src="https://github.com/user-attachments/assets/7cc5a6c2-c663-4c1d-a8b9-6db1f5d2cbde" width="230" alt="Pago"> |

## Funciones

**Clientes**
- Inicio de sesión con Google y perfil personalizado, sincronizado con Firestore.
- Catálogo con categorías, favoritos y productos sugeridos.
- Carrito y proceso de compra.
- Selector de país con prefijo telefónico automático (REST Countries).

**Administración**
- Alta, edición y eliminación de productos.
- Subida de imágenes a Firebase Storage.
- Cambios en tiempo real, con estados de carga y error.

> El pago con PayPal o tarjeta está pendiente de implementar.

## Tecnologías

| Área | Herramienta |
| --- | --- |
| Interfaz | Jetpack Compose, Material 3, Navigation Compose |
| Backend | Firebase Authentication, Cloud Firestore, Firebase Storage |
| Inyección de dependencias | Koin |
| Red | Retrofit, OkHttp, Kotlin Serialization |
| Imágenes | Coil 3 |

## Arquitectura

MVVM con repositorios separados de la interfaz:

```
core/data/domain/    interfaces de los repositorios
core/data/repoimpl/  implementaciones con Firebase
core/data/remote/    API de países
core/di/             módulos de Koin
features/            una carpeta por pantalla, con su ViewModel
```

## Cómo ejecutarlo

```bash
git clone https://github.com/fedorlit/Restaurant-FLK.git
```

Ábrelo en Android Studio y ejecuta `app`. Requiere Android 7.0 (API 24) o superior. Para usar tu propio backend, crea un proyecto en Firebase y sustituye `app/google-services.json`.

## Autor

**Fedor Litvinov** · [GitHub](https://github.com/fedorlit) · [Portfolio](https://fedorlitvinov.com)
