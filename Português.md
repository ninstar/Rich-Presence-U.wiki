<img alt="Card" src="https://i.imgur.com/iodPtfQ.png" width="100%">

**Rich Presence U • Manual**

1. [Guia do Usuário](#guia-do-usuário)  
1.1 [Recursos Adicionais](#recursos-adicionais)  
1.2 [Solução de Problemas](#solução-de-problemas)  
3. [Guia do Desenvolvedor](#guia-do-desenvolvedor)  
2.1 [Compilando](#compilando)  
2.2 [Overrides](#overrides)  

# Guia do Usuário

*Esta sessão foi feita para ser consultada por qualquer usuário.*

## Recursos Adicionais

### Temas

Você pode alternar entre tema **claro** e **escuro** ao clicar no ícone 🔆 no canto esquerdo-superior da interface.

### Detalhes predefinidos

Você pode alterar o conteúdo dos detalhes predefinidos (*Single Player, Multiplayer,* etc.) ao editar o arquivo ``details.txt``.
> Você pode ter **até 9** detalhes predefinidos.

##  Solução de Problemas

### **Soluções gerais** 

Os seguintes passos podem evitar/resolver problemas comuns relacionados ao funcionamento geral do jogo:

+ Vá até o arquivo ``.zip`` que você baixou contendo o aplicativo, clique com botão direito do mouse sobre o arquivo e vá em ``Propriedades``, marque a caixa ``Desbloquear`` e clique no botão **aplicar**, extraia o aplicativo novamente e então o execute como **administrador** se possível. Isso pode resolver problemas relacionadas a permissões.

+ Evite armazenar o aplicativo e seus arquivos em diretórios com caracteres especiais (Ex.: ``â,Ñ,ç,&.``). Se você ainda estiver tendo algum problema com inicialização do aplicativo, tente move-lo para o drive principal, geralmente ``C\``.

+ Se o aplicativo parece entrar em carregamentos infinitos ou não conseguir se conectar à internet, é provável que o seu sistema esteja impedindo o aplicativo de usar certos recursos de rede, verifique as configurações de antivírus e do firewall.

### Soluções específicas

• **O aplicativo está aberto na barra de tarefas, mas a janela não aparece.**
> Clique com o botão direito do mouse no ícone do Rich Presence U visível na barra de tarefas e selecione **maximizar**, a janela deve aparecer na sua tela principal novamente.

• **Atualizei o Rich Presence U, mas o aplicativo está fechando / travando quando tento iniciá-lo.**
> Feche o Rich Presence U, abra seu explorador de arquivos, na barra de endereço digite: ``%localappdata%\RPC_U``, vá para esse diretório e exclua todos os arquivos existentes, então abra o Rich Presence U novamente.

# Guia do Desenvolvedor

*Esta seção foi feita especificamente para desenvolvedores e pessoas interessadas em modificar o jogo.*

## Compilando

Para compilar a interface gráfica, você precisará de:

- *GameMaker Studio 2 - Runtime v2.3.0.401*.
	1. Baixe o repositório.
	2. Abra ``/Project/RPC_U.yyp`` como um projeto.
	3. Vá para **Build** > **Create Executable**.

>  Para obter informações sobre como rich presence funciona e como usar seus recursos, consulte a [documentação oficial](https://discord.com/developers/docs/rich-presence/how-to) fornecida pelo Discord.

## Overrides

### Redirecionamento de client

Você pode substituir qualquer plataforma do Rich Presence U para usar seus próprios ícones e títulos personalizados sem a necessidade de compilar o código-fonte novamente. O exemplo a seguir demonstrará como substituir o client do Wii U.

1. Configurando seus arquivos.

	O **diretório** para a plataforma que você está substituindo deve ser estruturado desta forma:
	```
	client.ini			A base de dados do client.
	fc.png				Ícone para tooltip de friend code.
	000.png				Ícone do 1º título.
	001.png				Ícone do 2º título.
	002.png				Ícone do 3º título.
	...png				Etc...
	```

	E o ** arquivo de banco de dados ** (``client.ini``) deve ser estruturado desta forma:
	```ini
	[CLIENT_0]

	ID = "012345678987654321"			# Client id do seu aplicativo Discord.

	T_000 = "%CUSTOM%"					# Entrada do 1º título, esse é um parâmetro especial.
	T_001 = "Super Brothers. 256"		# Entrada do 2º título
	T_002 = "The Game: Remastered DX"	# Entrada do 3º título
	T_... = "..."						# Etc...
	```
	> **Obs.:** Se você manter o parâmetro ``%CUSTOM%`` ele forçara que a barra de detalhes seja utilizada como um título, mas pode ser definida como um título predefinido assim como qualquer outra entrada.

	Aqui está o [diretório padrão](https://github.com/MarioSilvaGH/Rich-Presence-U/tree/master/Assets/WiiU) com os ícones e arquivo de banco de dados padrão para o cliente Wii U, você pode usá-lo como um modelo.

2. Envie seus arquivos em um host ou repositório, de preferência um do qual qualquer pessoa possa ter permissão para baixar arquivos (se você estiver planejando compartilhar esta modificação com outras pessoas).

3. Vá para [https://discord.com/developers](https://discord.com/developers/), crie um novo aplicativo (se não houver um), vá para a aba de rich presence e envie todos os seus ícones lá (incluindo ``fc.png``) seguindo exatamente os mesmos nomes de arquivo numerados que os arquivos em seu host.

4. Copie o **client id** do seu aplicativo Discord, volte para
``client.ini`` e cole-o no campo ``ID``.

5. Crie um novo arquivo nomeado ``NETWORK.cfg`` no mesmo diretório do aplicativo com o seguinte conteúdo:
	```ini
	[URLS]
	wiiu = "X"
	```
	> **X** é onde vai a URL do diretório que contém os ícones e o arquivo de banco de dados em seu host.

6. Abra o Rich Presence U e selecione a plataforma que você substituiu com o redirecionamento personalizado.