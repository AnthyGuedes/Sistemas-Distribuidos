# 🔌 Tutorial: Criando um Socket em Java

## 📌 O que é um Socket?
Um **socket** é um ponto de comunicação entre dois programas através de uma rede (TCP ou UDP).  
No Java, podemos usar:
- `ServerSocket` → para criar o **servidor**.  
- `Socket` → para o **cliente**.  

---

## 🔧 Pré-requisitos
- **Java JDK** instalado.  
- Editor de código (VS Code, IntelliJ, Eclipse, etc).  
- Conhecimento básico de Java.  

---

## 🖥️ Servidor (ServerSocket)

O servidor:
1. Cria um `ServerSocket` escutando em uma porta.  
2. Aguarda conexões de clientes.  
3. Se conecta e troca mensagens.  

```java
// Arquivo: Servidor.java
import java.io.*;
import java.net.*;

public class Servidor {
    public static void main(String[] args) {
        int porta = 12345; // porta de conexão

        try (ServerSocket serverSocket = new ServerSocket(porta)) {
            System.out.println("Servidor iniciado na porta " + porta);

            // Aguarda a conexão de um cliente
            Socket socket = serverSocket.accept();
            System.out.println("Cliente conectado: " + socket.getInetAddress());

            // Cria canais de entrada e saída
            BufferedReader entrada = new BufferedReader(
                new InputStreamReader(socket.getInputStream())
            );
            PrintWriter saida = new PrintWriter(socket.getOutputStream(), true);

            // Recebe mensagem do cliente
            String mensagem = entrada.readLine();
            System.out.println("Mensagem recebida: " + mensagem);

            // Responde ao cliente
            saida.println("Olá cliente! Mensagem recebida com sucesso.");

            socket.close();
            System.out.println("Conexão encerrada.");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
💻 Cliente (Socket)
O cliente:

Cria um Socket e conecta ao servidor.

Envia uma mensagem.

Recebe resposta.

java
Copiar código
// Arquivo: Cliente.java
import java.io.*;
import java.net.*;

public class Cliente {
    public static void main(String[] args) {
        String host = "localhost"; // pode ser IP do servidor
        int porta = 12345;

        try (Socket socket = new Socket(host, porta)) {
            System.out.println("Conectado ao servidor.");

            // Cria canais de comunicação
            BufferedReader entrada = new BufferedReader(
                new InputStreamReader(socket.getInputStream())
            );
            PrintWriter saida = new PrintWriter(socket.getOutputStream(), true);

            // Envia mensagem
            saida.println("Olá servidor, aqui é o cliente!");

            // Recebe resposta
            String resposta = entrada.readLine();
            System.out.println("Resposta do servidor: " + resposta);

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
▶️ Como Executar
1. Compile os arquivos:
bash
Copiar código
javac Servidor.java Cliente.java
2. Rode o servidor primeiro:
bash
Copiar código
java Servidor
3. Em outro terminal, rode o cliente:
bash
Copiar código
java Cliente
✅ Saída esperada
Servidor:

yaml
Copiar código
Servidor iniciado na porta 12345
Cliente conectado: /127.0.0.1
Mensagem recebida: Olá servidor, aqui é o cliente!
Conexão encerrada.
Cliente:

arduino
Copiar código
Conectado ao servidor.
Resposta do servidor: Olá cliente! Mensagem recebida com sucesso.
