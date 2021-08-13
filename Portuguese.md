<img alt="Card" src="https://i.imgur.com/IrMJGcd.png" width="100%">

**Rich Presence U • Manual**

1. [Guia do Usuário](#guia-do-usuário)  
1.1 [Solução de Problemas](#solução-de-problemas)  
2. [Guia do Desenvolvedor](#guia-do-desenvolvedor)  
2.1 [Compilando](#compilando)  
2.2 [Overrides](#overrides)  

# Guia do Usuário

*Esta seção foi feita para ser consultada por qualquer usuário.*

##  Solução de Problemas

### **Soluções gerais** 

Os seguintes passos podem evitar/resolver problemas comuns relacionados ao funcionamento geral do jogo:

+ Vá até o arquivo ``.zip`` que você baixou contendo o aplicativo, clique com botão direito do mouse sobre o arquivo e vá em ``Propriedades``, marque a caixa ``Desbloquear`` e clique no botão **aplicar**, extraia o aplicativo novamente e então o execute como **administrador** se possível. Isso pode resolver problemas relacionadas a permissões.

+ Evite armazenar o aplicativo e seus arquivos em diretórios com caracteres especiais (Ex.: ``â,Ñ,ç,&.``). Se você ainda estiver tendo algum problema com a inicialização do aplicativo, tente move-lo para o drive principal, geralmente ``C\``.

+ Se o aplicativo parece entrar em carregamentos infinitos ou não conseguir se conectar à internet, é provável que o seu sistema esteja impedindo o aplicativo de usar certos recursos de rede, verifique as configurações de antivírus e do firewall.

### Soluções específicas

• **O aplicativo está aberto na barra de tarefas, mas a janela não aparece.**
> Clique com o botão direito do mouse no ícone do Rich Presence U visível na barra de tarefas e selecione **maximizar**, a janela deve aparecer na sua tela principal novamente.

• **Atualizei o Rich Presence U, mas o aplicativo está fechando / travando quando tento iniciá-lo.**
> Feche o Rich Presence U, abra seu explorador de arquivos, na barra de endereço digite: ``%appdata%\RichPresenceU``, vá para esse diretório e exclua todos os arquivos existentes, então abra o Rich Presence U novamente.

• **Meu perfil do Discord não aparece no aplicativo e não consigo definir meu status.**
> Se estiver demorando muito ou uma mensagem de erro aparecer, clique no ícone no canto superior esquerdo para tentar uma reconexão manual. Se isso não funcionar, feche o aplicativo e aguarde alguns minutos antes de tentar novamente.

# Guia do Desenvolvedor

*Esta seção foi feita especificamente para desenvolvedores e pessoas interessadas em modificar o jogo.*

## Compilando

Para compilar a interface gráfica você precisará de:

- *GameMaker Studio 2 - Runtime v2.3.3.432*.
	1. Baixe o repositório.
	2. Abra ``/Project/RichPresenceU.yyp`` como um projeto.
	3. Vá para **Build** > **Create Executable**.

>  Para obter informações sobre como rich presence funciona e como usar seus recursos, consulte a [documentação oficial](https://discord.com/developers/docs/rich-presence/how-to) fornecida pelo Discord.

## Overrides

### Redirecionamento de client

Você pode redirecionar a base de dados padrão substituindo o primeiro link no `` database.ini`` pelo seu próprio.

O link da sua base de dados deve apontar para um arquivo estruturado [como este](https://github.com/ninstar/Rich-Presence-U/blob/master/DATABASE.cfg).

> Esse arquivo contém todas as referências a arquivos .csv com **títulos** para todas as regiões e os **client** ids dos aplicativos onde os ícones estão hospedados.

Para obter informações sobre como o banco de dados é configurado, consulte [Rich-Presence-U-DB] (https://github.com/ninstar/Rich-Presence-U-DB).
