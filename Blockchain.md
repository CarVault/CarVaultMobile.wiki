# Por qué Blockchain?
Hemos pensado que Blockchain es una tecnología bastante acertada para nuestro caso ya que por su propia definición, nos permite mantener la trazabilidad del ciclo de vida de los coches. Creemos que el uso de esta tecnología para este caso de uso nos proporciona una ventaja competitiva en el mercado de la transferencia de coches tanto para el comprador como para el vendedor de los coches:

1. Generando confianza en el comprador, aportando información fiable y verificada sobre los coches.
2. Aumentando el valor del coche del vendedor, ya que este posee la información contrastada del vehículo cómo activo, pudiendo este venderlo a un precio más alto.

# Smart Contracts
El primer paso para el desarrollo es crear la lógica del contrato inteligente. Contamos con dos contratos inteligentes:
## CarVault.sol
Este es el contrato principal de la aplicación. Contiene los métodos:
1. CreateCar: Creación de coches.
2. ChangeOwnership: Cambio de propietario del coche.
3. UpdateCv: Actualización de los caballos del coche.
4. UpdateKms: Actualización de los kilómetros del coche.
5. UpdateKmsAndCv: Actualización de los kilómetros y caballos del coche.
6. AddDocument: Se añade el id de los documentos a la lista de documentos que contiene cada coche.
7. DeleteCar: Borrado del coche especificado.
8. DeleteDocument: Borrado del documento especificado. 
9. Conjunto de getters del coche.
10. Link al código: [CarVault.sol](https://github.com/CarVault/CarVaultBack/blob/main/src/main/resources/solidity/contracts/CarVault.sol)
## Ownable.sol
Este es un contrato complementario con el cual aseguramos que solo nosotros podemos acceder a los metodos del contrato.
1. Link al código: [Ownable.sol](https://github.com/CarVault/CarVaultBack/blob/main/src/main/resources/solidity/contracts/Ownable.sol)
