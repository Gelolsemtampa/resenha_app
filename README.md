# 🍻 RESENHA APP

<p align="center">
  <strong>O app que coloca você dentro da resenha.</strong>
</p>

<p align="center">
  Uma plataforma criada para facilitar a descoberta, organização e participação em eventos universitários.
</p>

---

## 📌 Sobre o projeto

O **Resenha App** é uma aplicação voltada principalmente para **estudantes universitários**, com o objetivo de centralizar informações sobre festas, eventos e encontros em um único lugar.

A ideia surgiu a partir de um problema comum entre universitários: **muitos alunos acabam ficando de fora de festas e eventos por não terem acesso às informações ou por receberem essas informações de forma desorganizada.**

O Resenha App busca transformar essa experiência em algo simples:

> **Descobrir → Organizar → Encontrar os amigos → Curtir a resenha. 🍻**

---

## 🎯 Problema

Atualmente, informações sobre festas e eventos universitários costumam ficar espalhadas entre:

* 📱 Redes sociais
* 💬 Grupos de WhatsApp
* 📸 Stories
* 🎟️ Plataformas de venda de ingressos
* 👥 Grupos privados

Isso pode fazer com que estudantes **percam eventos, horários, locais ou informações importantes**.

O Resenha App propõe centralizar essas informações em uma única plataforma.

---

## 💡 Nossa solução

O aplicativo funcionará como uma **agenda social universitária**, permitindo que estudantes encontrem eventos, organizem sua participação e se encontrem com seus amigos.

### Principais funcionalidades

| Funcionalidade         | Descrição                                                |
| ---------------------- | -------------------------------------------------------- |
| 📅 **Calendário**      | Visualização e organização dos próximos eventos          |
| 🎉 **Party**           | Criação de grupos para participar dos eventos com amigos |
| 🧭 **Bússola Digital** | Auxílio para encontrar amigos dentro do evento           |
| ⏰ **Horários**         | Informações sobre início e término dos eventos           |
| 🎟️ **Ingressos**      | Integração futura com venda e gerenciamento de ingressos |
| 👥 **Comunidade**      | Conexão entre estudantes, organizadores e vendedores     |

---

## 👥 Público-alvo

### 🎓 Estudantes universitários

Principal público do aplicativo.

Podem utilizar a plataforma para:

* Descobrir eventos;
* Organizar sua agenda;
* Criar grupos com amigos;
* Encontrar amigos durante os eventos;
* Acompanhar horários e informações das festas.

### 🎪 Organizadores

Responsáveis pela criação e divulgação dos eventos.

### 🎟️ Vendedores de ingressos

Responsáveis pela comercialização e divulgação dos ingressos dos eventos.

---

## 🧑‍🎓 Persona

O usuário principal do Resenha App é o **estudante universitário que gosta de participar de eventos e festas**, mas muitas vezes acaba perdendo oportunidades por não encontrar as informações necessárias.

### Exemplo

> Um estudante descobre que seus amigos vão para uma festa no final de semana, mas não sabe o horário, local ou onde comprar o ingresso.
>
> Com o Resenha App, ele pode encontrar o evento, visualizar todas as informações, adicionar à sua agenda e criar uma **Party** com seus amigos.

---

## 🚀 Funcionalidades planejadas

### 📅 Calendário de eventos

O usuário poderá visualizar os eventos disponíveis organizados por data.

Será possível consultar:

* Nome do evento;
* Data;
* Horário de início;
* Horário de término;
* Local;
* Informações adicionais.

---

### 🎉 Party

As **Partys** serão grupos criados pelos próprios usuários para facilitar a organização entre amigos.

A Party poderá permitir:

* 👥 Adicionar amigos;
* 💬 Comunicação entre participantes;
* 📍 Encontrar integrantes durante o evento;
* 🎟️ Organizar a participação;
* 📅 Associar o grupo a um evento.

---

### 🧭 Bússola Digital

Uma das funcionalidades que diferencia o Resenha App é a possibilidade de encontrar amigos durante os eventos.

A ideia é utilizar informações de localização para indicar a direção aproximada em que determinado integrante da Party está.

> **"Mano, onde vocês estão?"**
>
> **"Abre o Resenha que a bússola te acha." 🧭**

---

## ⚠️ Riscos do projeto

### 🔐 Segurança e validação de usuários

Um dos principais desafios é garantir que a plataforma seja utilizada pelo público universitário.

Uma possibilidade seria utilizar o **e-mail institucional da universidade** durante o cadastro.

Porém, essa abordagem possui riscos. Caso um usuário compartilhe suas credenciais ou permita que terceiros utilizem sua conta, pessoas externas à comunidade universitária poderiam acessar o aplicativo.

Possíveis soluções futuras:

* Verificação de e-mail institucional;
* Confirmação de identidade;
* Autenticação em múltiplas etapas;
* Sistemas de identificação universitária;
* Detecção de atividades suspeitas.

---

### 🖥️ Sobrecarga dos servidores

Eventos de grande escala podem gerar milhares de acessos simultâneos.

Uma grande quantidade de usuários utilizando a Party e a localização ao mesmo tempo poderia causar:

* Sobrecarga dos servidores;
* Lentidão;
* Alto número de requisições;
* Problemas na atualização de localização;
* Indisponibilidade temporária.

Para uma implementação real, será necessário utilizar uma infraestrutura preparada para **escalabilidade e alta disponibilidade**.

---

### 📍 Privacidade e localização

A funcionalidade de bússola envolve dados de localização, tornando a privacidade um ponto importante do projeto.

O sistema deverá permitir que o usuário tenha controle sobre:

* Quando compartilhar sua localização;
* Quem pode visualizar sua posição;
* Por quanto tempo a localização será compartilhada;
* Como os dados serão armazenados.

---

## 🔮 Visão futura

Atualmente, o Resenha App está sendo desenvolvido como um **protótipo conceitual para apresentação acadêmica**.

Porém, o projeto foi pensado para futuramente se tornar uma aplicação real.

### Possíveis evoluções

* 📱 Aplicativo para Android e iOS;
* 🔐 Sistema completo de autenticação;
* 🎟️ Venda e validação de ingressos;
* 🧭 Localização em tempo real;
* 🗺️ Mapas dos eventos;
* 💬 Chat entre participantes;
* 🔔 Notificações;
* 🏫 Integração com universidades;
* 📊 Painel para organizadores;
* ☁️ Infraestrutura em nuvem;
* 📈 Sistema de métricas e análise de eventos.

---

## 🛠️ Tecnologias

> 🚧 **Em definição**

As tecnologias utilizadas serão definidas conforme o desenvolvimento do projeto avançar.

A arquitetura deverá ser planejada visando:

* Escalabilidade;
* Segurança;
* Facilidade de manutenção;
* Integração entre frontend e backend;
* Suporte a dispositivos móveis.

---

## 📂 Estrutura do projeto

A estrutura será definida conforme o desenvolvimento do aplicativo avançar.

```text
RESENHA_APP/
│
├── 📁 frontend/
│
├── 📁 backend/
│
├── 📁 database/
│
├── 📁 docs/
│
└── 📄 README.md
```

---

## 📊 Status

**🟡 Em desenvolvimento**

Atualmente o projeto está em fase de **prototipação e apresentação acadêmica**.

```text
[██████░░░░] 60% — Protótipo
```

> O objetivo é evoluir o projeto futuramente para uma aplicação funcional.

---

## 🤝 Contribuição

Durante a fase de desenvolvimento, novas funcionalidades e melhorias poderão ser adicionadas ao projeto.

Sugestões, correções e novas ideias serão avaliadas conforme a evolução do Resenha App.

---

## 📄 Licença

Este projeto está sendo desenvolvido inicialmente para **fins acadêmicos e de apresentação**.

---

<h3 align="center">

🍻 **RESENHA APP**

**Se tem festa, tem Resenha.**

</h3>