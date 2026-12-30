<p align="center">
  <img src="docs/assets/banner.svg" alt="Cifrado: César, Base64, ROT13 y Atbash, en el navegador. Un mensajero con casco corre con una carta que dice DWDTXH." width="100%">
</p>

# Cifrado

[![Demo en GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-lightgrey)](https://joako601.github.io/Cifrado/)

Cifrado es una página web que codifica y decodifica mensajes con cuatro métodos clásicos, para quien
empieza a estudiar criptografía.

Se creó para una clase sobre mecanismos de seguridad y cifrado, como herramienta del juego "Mensajes
Secretos del Frente", inspirado en las comunicaciones militares de la Segunda Guerra Mundial. El
Comandante escribe y cifra una orden, el Mensajero la transporta y el Operador de radio la descifra.

**[Abrir el cifrador](https://joako601.github.io/Cifrado/)**

<p align="center">
  <img src="docs/assets/cifrador.png" alt="El cifrador convierte ATAQUE AL NORTE en DWDTXH DO QRUWH con César y desplazamiento 3" width="420">
</p>

## Métodos

| Método | Qué hace | Clave |
|---|---|---|
| César | Desplaza cada letra un número de posiciones | El desplazamiento, de 0 a 25 |
| ROT13 | César con un desplazamiento fijo de 13 | No usa |
| Atbash | Invierte el alfabeto: A↔Z, B↔Y, C↔X | No usa |
| Base64 | Representa los datos con otro conjunto de caracteres | No usa |

César muestra la idea del cifrado simétrico: la misma clave sirve para cifrar y descifrar. Base64 no es
un cifrado, sino una codificación que cualquiera puede revertir.

**Ninguno de estos métodos es seguro para uso real.** Sirven para entender los principios básicos.

## Inicio rápido

Solo necesitas un navegador. Usa la [versión publicada](https://joako601.github.io/Cifrado/) o descarga el
proyecto y abre `index.html`:

```bash
git clone https://github.com/Joako601/Cifrado.git
cd Cifrado
```

1. Elige un método. Con César, escribe también el desplazamiento.
2. Escribe el mensaje y pulsa **Encriptar** o **Desencriptar**.
3. Pulsa **Copiar** para llevarte el resultado.

Funciona bien si `ATAQUE AL NORTE`, con César y desplazamiento 3, da `DWDTXH DO QRUWH`.

Todo el código está en [`index.html`](index.html): HTML, CSS y JavaScript, sin frameworks. El texto se
procesa en el navegador. La página solo descarga dos tipografías de Google Fonts.

## Limitaciones conocidas

- César, ROT13 y Atbash solo cambian las letras de la A a la Z. La `ñ`, las vocales con acento, los
  números y los signos quedan igual.
- **Copiar** no avisa si funcionó, y también copia los mensajes de error.
- No tiene pruebas automáticas.

## Autores

- **Joaquin Uriona**, Backend Developer Jr. Desarrolló la página.
  [GitHub](https://github.com/Joako601) · [LinkedIn](https://www.linkedin.com/in/joaquin-uriona-3b47133ab/)
- **Jesús Fernando Castro Hernández**. Escribió la documentación original.
  [GitHub](https://github.com/Fernando-Castro-Hernandez)

## Licencia

Proyecto educativo desarrollado para fines académicos. Uso libre para aprendizaje y demostraciones.
