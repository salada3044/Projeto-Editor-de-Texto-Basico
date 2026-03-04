# 📝 Projeto Editor de Texto Básico (JavaFX)

## 📌 Sobre o Projeto

<img src="img/Projeto Editor de Texto Básico.png"/>

O **ProjetoEditorBasico** é uma aplicação desktop desenvolvida em **Java** utilizando **JavaFX**, que funciona como um editor de texto simples.

O sistema permite que o usuário:

- Digite e edite textos livremente
- Salve o conteúdo em um arquivo `.txt` no computador

É um projeto focado em manipulação de interface gráfica e escrita de arquivos no sistema.

---

## 🖥️ Tecnologias Utilizadas

- Java (JDK 11 ou superior recomendado)
- JavaFX
- Classe `PrintWriter` (gravação de arquivos)
- Classe `FileChooser` (seleção de local para salvar)
- Layout `BorderPane`
- Programação Orientada a Objetos (POO)

---

## 📂 Estrutura do Projeto

Arquivo principal:

ProjetoEditorBasico.java

Classe principal:

public class ProjetoEditorBasico extends Application

---

## 🧠 Funcionamento do Sistema

### 🔹 Componentes Utilizados

- `Stage` → Janela principal
- `Scene` → Cena da aplicação
- `TextArea` → Área editável para digitação
- `Button` → Botão para salvar
- `ToolBar` → Barra superior com botão
- `BorderPane` → Layout principal
- `FileChooser` → Janela para escolher onde salvar
- `PrintWriter` → Escrita do conteúdo no arquivo

---

## ⚙️ Estrutura da Interface

Layout principal:

BorderPane

Organização:

- Top → `ToolBar` com botão "Salvar"
- Center → `TextArea` ocupando o restante da tela

Tamanho da janela:

800 x 600

Título da janela:

Editor de Texto Básico

---

## 💾 Funcionamento do Botão Salvar

Quando o usuário clica em **Salvar**:

1. Abre uma janela de seleção de arquivo (`FileChooser`)
2. O usuário escolhe o local e nome do arquivo
3. O conteúdo da `TextArea` é gravado no arquivo selecionado

Trecho do evento:

botaoSalvar.setOnAction(e -> salvarTexto(areaEditavel));

---

## 🧾 Método Responsável por Salvar

private void salvarTexto(TextArea textArea){

 FileChooser fileChooser = new FileChooser();  
 fileChooser.setTitle("Salvar Arquivo de Texto");  
 File file = fileChooser.showSaveDialog(null);  

 if (file != null){  
  try (PrintWriter writer = new PrintWriter(file)){  

   writer.println(textArea.getText());  

  } catch (Exception e) {  
   System.out.println(e.getMessage());  
  }  
 }  
}

### 🔎 O que acontece nesse método:

- Cria um `FileChooser`
- Abre a janela de salvar
- Se o usuário escolher um arquivo:
  - Cria um `PrintWriter`
  - Escreve o texto da `TextArea`
  - Fecha automaticamente o arquivo (try-with-resources)

---

## ▶️ Como Compilar

Caso o JavaFX não esteja configurado como variável de ambiente:

javac --module-path CAMINHO_DO_JAVAFX/lib --add-modules javafx.controls ProjetoEditorBasico.java

---

## ▶️ Como Executar

java --module-path CAMINHO_DO_JAVAFX/lib --add-modules javafx.controls ProjetoEditorBasico

Substitua CAMINHO_DO_JAVAFX pelo caminho da pasta `lib` do JavaFX no seu computador.

---

## 🧠 Conceitos Aplicados

- Herança da classe `Application`
- Manipulação de eventos (`setOnAction`)
- Manipulação de arquivos
- Uso de `try-with-resources`
- Layout com `BorderPane`
- Componentes JavaFX
- Separação de responsabilidades (método para salvar)

---

## 📈 Possíveis Melhorias Futuras

- Adicionar botão "Abrir arquivo"
- Adicionar botão "Novo"
- Implementar atalhos de teclado (Ctrl+S)
- Adicionar contador de palavras
- Implementar barra de status
- Adicionar suporte a múltiplos formatos (.txt, .md)
- Criar versão `.jar` executável
- Aplicar CSS para melhorar o design

---

## 👨‍💻 Autor

Projeto desenvolvido para fins educacionais em Java e JavaFX.

---

## 📄 Licença

Uso livre para aprendizado.