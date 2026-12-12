# 🕵️ Informe del detective: HDLimon

| | |
|---|---|
| **Detective** | HDLimon |
| **Placa** | LIMON123 |
| **Cuenta pública** | [`GC6PKA7LZ6LGXXNTPJMTDP47NEK3PIVZKLWNF5UVAERSMGDR5INXFYQC`](https://stellar.expert/explorer/testnet/account/GC6PKA7LZ6LGXXNTPJMTDP47NEK3PIVZKLWNF5UVAERSMGDR5INXFYQC) |
| **Presupuesto** | 0.04 USDC |
| **Gasto total** | 0.0385 USDC |
| **Sospechoso acusado** | kapchi |
| **Resultado** | ✅ Caso resuelto en el intento 1 · puesto 11 del ranking |

## Compras (cada una es un pago x402 público en Stellar testnet)

| Compra | Precio | Pago en Stellar Expert |
|---|---|---|
| `GET /pista/1` | 0.001 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/03ba3b4ef3ff6b94121b0984cb29871f54b052e39854acdcbc79084baa9767c9) |
| `GET /pista/2` | 0.002 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/ced45dfa5097ae1da2e193c0def4581a3498c0aec53aa79a6f691f02eccecdd7) |
| `GET /pista/4` | 0.0011 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/98673d104cd482c61bef63bdfd1f5dce948e95a1887d1959613562decaa07796) |
| `GET /pista/3` | 0.003 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/0af9e92be2d1c417d69332dd714d8f8bef5e21dab7a1b674d59f8ab1a7a0b231) |
| `GET /interrogar/timpu` | 0.0054 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/c3a1c5f6ecda0248a150cb272520817ecd13113e8b6b8721bfb888c832301d04) |
| `GET /interrogar/lechon` | 0.0053 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/1d798e9c7a422175fc77995ca9b14d556cfe1f58aa8fab2da0a2d4e4700917da) |
| `GET /interrogar/api` | 0.0055 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/e3d3bdc5ef879f318d34945125ffbc9ff8937474e32d48e4862e48cb81608c87) |
| `GET /interrogar/kapchi` | 0.0052 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/adddf6714261711807567074d49966cef33ad153f23192aeec341be8ed1025d4) |
| `POST /acusar` → kapchi | 0.01 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/06e5065391645defb830f63f38450620acf5535eb1980fa62a2fee0400263cea) |

## Razonamiento

Paso 1 · comprar GET /pista/1: Obtener información sobre el candado del almacén para identificar posibles accesos.

Paso 2 · comprar GET /pista/2: Necesito saber si hubo apagón que pueda haber cubierto el robo y quién lo provocó.

Paso 3 · comprar GET /pista/4: Obtener pista física que puede indicar al culpable

Acusé a kapchi: tenía llave y guarda sus quesos en el almacén. Además, Api vio a alguien con una manta de quesera transportando algo grande cerca del lugar del robo.

---
_Generado con `pnpm caso:cerrar`. Caso: El Caso del Choclo Gigante · Stellar AI Lab - Cusco · red: Stellar testnet._
