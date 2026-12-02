# Conector de impresión de Farol

Este repositorio sólo publica el **instalador** del Conector de impresión de [Farol](https://app.farol.cr)
para Windows. El código vive en el repositorio de Farol; aquí no hay código fuente.

## Descargar

**[farol-conector-setup.exe](https://github.com/dimerso-global/farol-conector/releases/latest/download/farol-conector-setup.exe)**
(la última versión, siempre en el mismo enlace). Las versiones anteriores están en
[Releases](https://github.com/dimerso-global/farol-conector/releases).

## Qué hace

Es un programa chico que corre en segundo plano en la computadora de la caja. Farol le manda los
tiquetes y él los imprime por la impresora de Windows, con corte de papel, cajón de dinero y tildes.
Sólo escucha en la misma computadora (`127.0.0.1:22548`) y sólo acepta pedidos de Farol.

## Instalar

1. Descarga `farol-conector-setup.exe` y ábrelo.
2. Windows puede avisar «Windows protegió su PC» porque el instalador no está firmado: toca
   **Más información → Ejecutar de todas formas**.
3. Acepta el permiso de administrador y toca **Instalar**.
4. Vuelve a Farol: lo encuentra solo. En **Configuración → Impresora**, elige la impresora y toca
   «Imprimir prueba».

Para comprobar que corre, abre <http://127.0.0.1:22548/health> en el navegador de esa computadora.

## Desinstalar

Configuración de Windows → Aplicaciones → «Conector de impresión de Farol» → Desinstalar.
