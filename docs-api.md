### Login JWT:
Para me logar apos estar configurada em um projeto django, mando uma requisição ao url api/token/ com meu username e uma senha, ai será retornado meu token.
**Exemplo: 
Envio: 
{
"username":"thales1337",
"password":"user"
}
Recebo:
{
"refresh":
"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTc0MjI1OTY3MiwiaWF0IjoxNzQyMTczMjcyLCJqdGkiOiJhZTBhODJhYzg4NGI0ZGJkOTU1M2M5MWM3NTA0ODk4OSIsInVzZXJfaWQiOjF9.VIdm3lsOoovnBUrZEZ9B-kUjK24h4ezBZ_lioT2aQL8",

"access":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzQyMTczNTcyLCJpYXQiOjE3NDIxNzMyNzIsImp0aSI6IjgwZmY4MWM1MGFjYzQxMTJhOWVkNjRlZTRlMjdmMThmIiwidXNlcl9pZCI6MX0.X1uMz1QZIFuCDlE5RlocygUBxtaVomwHZAvfHs_q6mA"
}
 
Apos isso, para se ter acesso as requisições protegidas necessita-se passar o parametro no header da requisição authorization  Bearer e o seu token da seguinte forma:
{
"Authorization": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzQyMTczNTcyLCJpYXQiOjE3NDIxNzMyNzIsImp0aSI6IjgwZmY4MWM1MGFjYzQxMTJhOWVkNjRlZTRlMjdmMThmIiwidXNlcl9pZCI6MX0.X1uMz1QZIFuCDlE5RlocygUBxtaVomwHZAvfHs_q6mA"
}


### Registrando advogados 
Para registrar novos advogados, deve-se passar uma requisição para o "url/api/token"
de acordo com o exemplo desse #json

`headers = {
"ApiKey" : "3f0c35dc-73b4-4c7d-862e-09ee041c5a7c"
} 
context ={
	"nome":"GuguMaluco",
	"rg":"2312323",
	"cpf":"244442323",
	"sexo":"feminino",
	"email":"guguturismo@gmail.com",
	"senha":"user123"
}
`
## Recuperação de senha
Para recuperar a senha é necessário o envio de uma requisição para  o endereço
"url/api/emailRequestSenha/" ele retornara um #json confirmando um envio de uma mensagem personalizada ao email cadastrado do usuário, nó email terá uma url com o token necessário para a alteração de senha.
Após se obter esse token, envia uma requisição para -> url/api/resetPassword/{TOKEN}
com o corpo dela desse jeito #json 

`context ={
"password":"novasenha"
}`