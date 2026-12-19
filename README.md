# Projeto da DIO
Neste projeto, criamos 2 máquinas, uma com Kali e outra com Metasploitable 2 com intuito de explorar vulnerabilidades dentro dessa máquina.

Começamos o projeto rodando um NMAP para o IP da máquina Meta, para identificar serviços e portas abertas:
Rodando NMAP:

<img width="789" height="326" alt="nmap" src="https://github.com/user-attachments/assets/5bc24a85-a209-467a-92b5-e4eb95fc37be" />

Após identificar os serviços e portas, iniciamos a analise do FTP, rodamos um brute force através do aplicativo Medusa com uma lista que criamos:

Rodando comando com a lista:

<img width="789" height="326" alt="medusa" src="https://github.com/user-attachments/assets/7732a01f-db96-4878-af57-26979ee8cb77" />

Acessando o FTP:

<img width="797" height="326" alt="ftp" src="https://github.com/user-attachments/assets/f5598c69-fc84-4838-827f-9845bea92b46" />

Com isso conseguimos logar no FTP.

Depois realizamos uma analise via devtools do navegador o DVWA onde identificamos os parâmetros e iniciamos o ataque através do Medusa com a mesma lista criada anteriormente:

<img width="804" height="601" alt="parametros" src="https://github.com/user-attachments/assets/a3308e92-61e4-4948-97d2-2d176923c6cf" />

Lista de usuários:

<img width="804" height="605" alt="smb-users" src="https://github.com/user-attachments/assets/b3e64a75-19d4-4a9e-87ef-a103b7083386" />

Sucesso:

<img width="804" height="601" alt="sucesso-dvwa" src="https://github.com/user-attachments/assets/f9f668c2-8a9a-4cc4-936d-8e93e0af6634" />


OBS.: Verifiquei que a mesma senha estava comentada no código:

<img width="804" height="578" alt="senha-web" src="https://github.com/user-attachments/assets/b1e6a86c-360c-43e6-8d7f-b2495f0f6789" />

E por último iniciamos um ataque ao samba, utilizando uma lista de usuários e senhas, onde conseguimos o acesso Admin:

Rodando o ENUM:

<img width="804" height="601" alt="enum" src="https://github.com/user-attachments/assets/42492e7c-4ceb-4710-8f6e-c3f417251e10" />

Criando lista de usuários:

<img width="804" height="605" alt="Criando-lista-smb" src="https://github.com/user-attachments/assets/cc832410-3597-4fe1-8caa-e851620d515f" />

Criando lista com senhas:

<img width="863" height="648" alt="Criando-lista-de-senhas" src="https://github.com/user-attachments/assets/32193fd0-8971-47e8-88f0-5ced4986227e" />

Conta Funcionando:

<img width="804" height="605" alt="conta-funcionando" src="https://github.com/user-attachments/assets/27f63318-3b16-4c4a-8a4c-570ce7068e68" />



