## JWT Instruction
- Use this website https://randomkeygen.com/ to generate JWT secret key and set `jwtSecret` in `application.yml`
- Set `jwtExpirationMs` field in `application.yml`

<img width="193" alt="Zrzut ekranu 2022-12-10 o 17 15 23" src="https://github.com/czyzewskijakub/SkyFlow-Backend/assets/101408187/89668e25-16ae-4cae-a772-d087ebf3cf22">

Example: 

jwtSecret: 1BC1A64D6535516C1DF426354EDB31BC1A64D6535516C1DF426354EDB3

jwtExpirationMs: 900000 (15 minutes)



Notes:
- Application uses HS256 signature algorithm