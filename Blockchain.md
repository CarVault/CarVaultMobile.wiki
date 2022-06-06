# Por qué Blockchain?
Hemos pensado que Blockchain es una tecnología bastante acertada para nuestro caso ya que por su propia definición, nos permite mantener la trazabilidad del ciclo de vida de los coches. Creemos que el uso de esta tecnología para este caso de uso nos proporciona una ventaja competitiva en el mercado de la transferencia de coches tanto para el comprador como para el vendedor de los coches:

1. Generando confianza en el comprador, aportando información fiable y verificada sobre los coches.
2. Aumentando el valor del coche del vendedor, ya que este posee la información contrastada del vehículo cómo activo, pudiendo este venderlo a un precio más alto.

# Proceso
## Smart Contracts
El primer paso para el desarrollo es crear la lógica del contrato inteligente. Contamos con dos contratos inteligentes:
### CarVault.sol
Este es el contrato principal de la aplicación.
[CarVault.sol](https://github.com/CarVault/CarVaultBack/blob/main/src/main/resources/solidity/contracts/CarVault.sol)
### Ownable.sol
Este es un contrato complementario con el cual aseguramos que solo nosotros podemos acceder a los metodos del contrato.
[Ownable.sol](https://github.com/CarVault/CarVaultBack/blob/main/src/main/resources/solidity/contracts/Ownable.sol)
