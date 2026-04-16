# Documentación del SDK de Become React Native 

## Descripción general

El SDK de verificación de identidad para aplicaciones React Native. Permite la captura de documentos, validación biométrica facial (liveness) y verificación de identidad en un flujo integrado.

---

## Requerimientos

| Plataforma | Versión mínima |
|------------|----------------|
| React Native | >= 0.76 |
| iOS | 16.0+ |
| Android | SDK 24+ (Android 7.0) |
| Node.js | >= 20 |

---

## Dependencias

El SDK requiere las siguientes **peer dependencies** instaladas en el proyecto host:

| Paquete | Uso |
|---------|-----|
| `react-native-safe-area-context` | Manejo de áreas seguras en la UI del SDK |
| `react-native-webview` | Flujo de verificación biometrica (liveness via Idemia) |

> **Nota:** El escaneo de documentos (Microblink) viene incluido dentro del SDK. Sin embargo, las **llaves de licencia** de Microblink son específicas para cada aplicación (vinculadas al Bundle Identifier en iOS y al Application ID en Android), por lo que deben ser proporcionadas por el cliente a través del parámetro `microblinkLicenseKeys` en la configuración del SDK. BecomeDigital le proporcionará las llaves correspondientes a su aplicación.

---

## Instalación

El SDK se distribuye como un archivo `.tgz` empaquetado. BecomeDigital le proporcionará el archivo (por ejemplo `react-native-verification-sdk-x.x.x.tgz`).

### 1. Agregar el archivo al proyecto

Copiar el archivo `.tgz` en la raíz de su proyecto React Native (o en una carpeta dedicada, por ejemplo `libs/`):

```
mi-proyecto/
  libs/
    react-native-verification-sdk-0.1.0.tgz
  src/
  ios/
  android/
  package.json
```

### 2. Instalar el SDK desde el archivo local

```bash
# npm
npm install ./libs/react-native-verification-sdk-0.1.0.tgz

# yarn
yarn add file:./libs/react-native-verification-sdk-0.1.0.tgz
```

Esto registrará la dependencia en su `package.json` automáticamente:

```json
{
  "dependencies": {
    "react-native-verification-sdk": "file:./libs/react-native-verification-sdk-0.1.0.tgz"
  }
}
```

### 3. Instalar peer dependencies

```bash
# npm
npm install react-native-safe-area-context react-native-webview

# yarn
yarn add react-native-safe-area-context react-native-webview
```

### 4. Instalar pods (iOS)

```bash
cd ios && pod install && cd ..
```

> **Nota:** No se requiere configuración adicional de licencias, URLs de liveness ni redirect URLs. Todos estos valores se resuelven internamente por el SDK.

### Actualizar a una nueva versión

Cuando reciba un nuevo archivo `.tgz`:

1. Reemplazar el archivo anterior en `libs/`
2. Reinstalar:

```bash
# npm
npm install ./libs/react-native-verification-sdk-X.X.X.tgz

# yarn
yarn add file:./libs/react-native-verification-sdk-X.X.X.tgz
```

3. Reinstalar pods en iOS:

```bash
cd ios && pod install && cd ..
```

4. Recompilar Android:

```bash
cd android && ./gradlew clean && cd ..
```

---

## Configuración por plataforma

### iOS

#### Podfile

Asegurar que la versión mínima de iOS sea **16.0** en el `Podfile`:

```ruby
platform :ios, '16.0'
```

Ejecutar la instalación de pods:

```bash
cd ios && pod install
```

> El SDK incluye un `.xcframework` nativo para el escaneo de documentos. Este se enlaza automáticamente al ejecutar `pod install`.

#### Info.plist

Agregar la descripción de uso de cámara en `ios/<NombreApp>/Info.plist`:

```xml
<key>NSCameraUsageDescription</key>
<string>La cámara es necesaria para capturar documentos y verificar tu identidad.</string>
```

---

### Android

#### build.gradle (proyecto raíz)

Verificar las versiones mínimas en `android/build.gradle`:

```gradle
ext {
    buildToolsVersion = "36.0.0"
    minSdkVersion = 24
    compileSdkVersion = 36
    targetSdkVersion = 36
    ndkVersion = "27.1.12297006"
    kotlinVersion = "2.1.20"
}
```

#### gradle.properties

Asegurar que estas propiedades estén habilitadas en `android/gradle.properties`:

```properties
android.useAndroidX=true
hermesEnabled=true
```

> El módulo nativo de Android para escaneo de documentos se enlaza automáticamente vía autolinking de React Native. No se requiere configuración manual.

---

## Permisos

### iOS

| Permiso | Clave en Info.plist | Descripción |
|---------|---------------------|-------------|
| Cámara | `NSCameraUsageDescription` | Requerido para captura de documentos y liveness |

### Android

Los permisos de cámara se solicitan en tiempo de ejecución automáticamente por el SDK. No se requiere declaración adicional en el `AndroidManifest.xml`.

---

## Uso del SDK

### Importar

```typescript
import { VerificationSDK, DocumentType } from 'react-native-verification-sdk';
```

### Renderizar el componente

El SDK se integra como un componente React. Se recomienda presentarlo dentro de un `Modal` de pantalla completa:

```tsx
import React, { useState } from 'react';
import { Modal, View, StyleSheet } from 'react-native';
import { VerificationSDK, DocumentType } from 'react-native-verification-sdk';

function App() {
  const [isVisible, setIsVisible] = useState(false);

  return (
    <>
      {/* Botón u otro trigger para abrir el SDK */}

      <Modal visible={isVisible} animationType="slide">
        <View style={styles.container}>
          <VerificationSDK
            config={{
              clientId: 'TU_CLIENT_ID',
              clientSecret: 'TU_CLIENT_SECRET',
              contractId: 'TU_CONTRACT_ID',
              userId: 'IDENTIFICADOR_USUARIO',
              documentTypes: [DocumentType.DNI, DocumentType.PASSPORT],
              microblinkLicenseKeys: {
                ios: 'TU_LICENCIA_IOS',
                android: 'TU_LICENCIA_ANDROID',
              },
            }}
            onCompleted={(result) => {
              console.log('Verificación exitosa:', result);
              setIsVisible(false);
            }}
            onError={(error) => {
              console.log('Error en verificación:', error);
              setIsVisible(false);
            }}
          />
        </View>
      </Modal>
    </>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#FFFFFF',
  },
});
```

---

## Parámetros de configuración

El objeto `config` del componente `VerificationSDK` acepta los siguientes parámetros:

### Obligatorios

| Parámetro | Tipo | 
|-----------|------|
| `clientId` | `string` |
| `clientSecret` | `string` |
| `contractId` | `string` |
| `userId` | `string` |
| `documentTypes` | `DocumentType[]` |
| `microblinkLicenseKeys` | `MicroblinkLicenseKeys` |
| `customerLogo` | `ImageSourcePropType \| string` |
| `customLocalizationFileName` | `string` |

### Tipo completo

```typescript
import type { MicroblinkLicenseKeys } from 'react-native-verification-sdk';

type VerificationConfig = {
  clientId: string;
  clientSecret: string;
  contractId: string;
  documentTypes: DocumentType[];
  userId: string;
  microblinkLicenseKeys: MicroblinkLicenseKeys;
  customerLogo?: ImageSourcePropType | string;
  customLocalizationFileName?: string;
};

type MicroblinkLicenseKeys = {
  ios: string;
  android: string;
};
```

> **Nota:** Cada licencia de Microblink está vinculada al **Bundle Identifier** (iOS) y al **Application ID** (Android) de la app. BecomeDigital le proporcionará las llaves correspondientes a su aplicación.

---

## Tipos de documento

El enum `DocumentType` define los documentos soportados:

```typescript
import { DocumentType } from 'react-native-verification-sdk';
```

| Constante | Descripción |
|-----------|-------------|
| `DocumentType.DNI` | Documento nacional de identidad / cédula |
| `DocumentType.PASSPORT` | Pasaporte |
| `DocumentType.DRIVERLICENSE` | Licencia de conducción |

### Ejemplo

```typescript
// Un solo tipo de documento
documentTypes: [DocumentType.DNI]

// Múltiples tipos
documentTypes: [DocumentType.DNI, DocumentType.PASSPORT, DocumentType.DRIVERLICENSE]
```

---

## Manejo de respuestas

El componente `VerificationSDK` recibe dos callbacks:

### `onCompleted`

Se invoca cuando la verificación finaliza exitosamente.

```typescript
onCompleted: (result: BDIdentityVerificationResponse) => void
```

### `onError`

Se invoca cuando ocurre un error durante la verificación.

```typescript
onError: (error: string) => void
```

### Ejemplo

```tsx
<VerificationSDK
  config={config}
  onCompleted={(result) => {
    // result.responseStatus => 'SUCCESS'
    // result.message => Descripción del resultado
    // result.responseDictionary => Datos adicionales de la verificación
    // result.toJson() => String JSON del resultado completo
    console.log(result.toJson());
  }}
  onError={(error) => {
    // error => Mensaje de error descriptivo
    console.log('Error:', error);
  }}
/>
```

---

## Modelo de respuesta

### BDIdentityVerificationResponse

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `message` | `string` | Descripción del resultado de la verificación |
| `responseDictionary` | `Record<string, unknown> \| undefined` | Diccionario con los datos de respuesta del proceso |
| `responseStatus` | `BDIdentityVerificationResponseStatusType` | Estado del proceso |


### BDIdentityVerificationResponseStatusType

| Estado |Descripción |
|--------|-------------|
| `SUCCESS` | La verificación se completó exitosamente |
| `ERROR` | Ocurrió un error en el proceso |
| `PENDING` | La verificación está pendiente de completar |
| `NOFOUND` | No se encontró información del usuario |

---

## Errores comunes

### 1. Parámetros vacíos

**Mensaje:** `"clientId is required"`, `"clientSecret is required"`, etc.

**Causa:** Los parámetros `clientId`, `clientSecret`, `contractId`, `userId`, `documentTypes` o `microblinkLicenseKeys` están vacíos o no fueron proporcionados.

**Solución:** Verificar que todos los parámetros obligatorios del `config` contengan valores válidos antes de renderizar el SDK.


## Personalización

### Logo personalizado

Se puede pasar un logo personalizado mediante `require()` para imágenes locales o una URI remota:

```tsx
// Imagen local
config={{
  ...otherConfig,
  customerLogo: require('./assets/mi_logo.png'),
}}
```

---

## Ejemplo completo

```tsx
import React, { useState } from 'react';
import {
  Modal,
  View,
  Text,
  TouchableOpacity,
  StyleSheet,
  Alert,
} from 'react-native';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import {
  VerificationSDK,
  DocumentType,
} from 'react-native-verification-sdk';
import type { BDIdentityVerificationResponse } from 'react-native-verification-sdk';

export default function App() {
  const [sdkVisible, setSdkVisible] = useState(false);

  const handleCompleted = (result: BDIdentityVerificationResponse) => {
    setSdkVisible(false);

    Alert.alert(
      'Verificación exitosa',
      `Estado: ${result.responseStatus}\n${result.message}`
    );

    // Acceder a datos de la respuesta
    if (result.responseDictionary) {
      console.log('Datos:', result.responseDictionary);
    }
  };

  const handleError = (error: string) => {
    setSdkVisible(false);
    Alert.alert('Error', error);
  };

  return (
    <SafeAreaProvider>
      <View style={styles.screen}>
        <TouchableOpacity
          style={styles.button}
          onPress={() => setSdkVisible(true)}
        >
          <Text style={styles.buttonText}>Iniciar verificación</Text>
        </TouchableOpacity>
      </View>

      <Modal visible={sdkVisible} animationType="slide">
        <View style={styles.sdkContainer}>
          <VerificationSDK
            config={{
              clientId: 'TU_CLIENT_ID',
              clientSecret: 'TU_CLIENT_SECRET',
              contractId: 'TU_CONTRACT_ID',
              userId: 'usuario_123',
              documentTypes: [
                DocumentType.DNI,
                DocumentType.PASSPORT,
                DocumentType.DRIVERLICENSE,
              ],
              microblinkLicenseKeys: {
                ios: 'TU_LICENCIA_IOS',
                android: 'TU_LICENCIA_ANDROID',
              },
              customerLogo: require('./assets/logo.png'),
            }}
            onCompleted={handleCompleted}
            onError={handleError}
          />
        </View>
      </Modal>
    </SafeAreaProvider>
  );
}

const styles = StyleSheet.create({
  screen: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
  sdkContainer: {
    flex: 1,
    backgroundColor: '#FFFFFF',
  },
  button: {
    backgroundColor: '#007AFF',
    paddingHorizontal: 32,
    paddingVertical: 14,
    borderRadius: 10,
  },
  buttonText: {
    color: '#FFFFFF',
    fontSize: 16,
    fontWeight: '600',
  },
});
```