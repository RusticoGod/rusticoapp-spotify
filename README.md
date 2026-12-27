# RUSTICOapp Spotify

Modificación personal basada en [Spotifast](https://github.com/crmne/spotifast) 0.19.0. Este repositorio contiene el código fuente de la app personalizada; no es un producto oficial de Spotify.

La app conserva la licencia MIT del proyecto original. Consulta [LICENSE](LICENSE) y el repositorio original para conocer su procedencia.

## Compilar en Windows

Instala Rust y los requisitos de compilación indicados por Spotifast. Desde la raíz del proyecto:

```powershell
cargo build --release --locked --no-default-features --features soloist-native-audio --bin spotifast
```

El ejecutable compilado queda en `target/release/spotifast.exe`.