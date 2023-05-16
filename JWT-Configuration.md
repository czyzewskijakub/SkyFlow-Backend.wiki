## JWT Instruction
- Use this website https://randomkeygen.com/ to generate JWT secret key and set `jwtSecret` in `application.yml`
- Set `jwtExpirationMs` field in `application.yml`

![image](https://github.com/czyzewskijakub/SkyFlow/assets/101408187/a967f233-4e53-4fe2-8579-9596facb0bdb)

Example: 

jwtSecret: 1BC1A64D6535516C1DF426354EDB3

jwtExpirationMs: 900000 (15 minutes)



Notes:
- Application uses HS256 signature algorithm