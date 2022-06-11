No próprio fórum do AAPanel as instruções de configuração do SSL com Cloudflare são para desativar o principal recurso de segurança, o proxy e usar apenas o DNS, mas isso não é necessário e neste tutorial vou explicar brevemente como usar o Cloudflare como DNS, SSL e Proxy para domínios personalizados do painel do AAPanel em seu servidor. 

Importante! Esta era a única coisa que me deixava inseguro em usar o AAPanel, mas depois de uma série de estudos, comparações e análises, concluo que o AAPanel é o melhor gerenciador opensource que existe no mercado até o momento. Ele é bem completo, pode acreditar.

Passos

1. Acesse o Firewall do seu servidor e libere [uma destas portas](https://developers.cloudflare.com/fundamentals/get-started/reference/network-ports/) HTTPS para utilizar no Painel: 443, 2053, 2083, 2087, 2096 ou 8443. Certifique-se que esta porta também esteja liberada no menu SECURITY do AAPanel
2. Acesse seu Panel no AAPanel e no menu SETTINGS, desative o SSL
3. Acesse o Cloudflare e aponte seu domínio para o IP do servidor com um registro A. Se você vai usar um subdomínio para acessar o servidor, então aponte ele também para o IP utilizando um registro A, acesse o menu SSL/TLS e na opção NOMES DE HOSTS PERSONALIZADOS cadastre os subdomínios desejados, lembrando de deixá-los configurados de maneira que apareça ATIVO na tela. 
4. Ainda no Cloudflare, desative (por enquanto) o proxy, acessando o domínio, na aba VISÃO GERAL e clique em PAUSAR CLOUDFLARE NO SITE
5. No Cloudflare, acesse o menu SSL/TLS e clique na opção CERTIFICADOS DO CLIENTE
6. Clique em CRIAR CERTIFICADO e clique em CRIAR. Copie os códigos CERTIFICADO e CHAVE PRIVADA e deixe salvo em um bloco de notas.
7. Agora acesse seu Painel AAPanel e na aba SETTINGS altere a PANEL PORT (coloque a porta liberada no firewall), coloque o domínio ou subdomínio desejado em DOMAIN (sem http ou https) e clique em SAVE. Você deverá logar agora utilizando o domínio, burle os avisos de segurança do navegador.
8. Acesso o Panel e entre em SETTINGS novamente. Habilite o SSL (se já estava habilitado, desabilite e habilite) e escolha a opção I HAVE A CERTIFIED. Cole aí os códigos copiados do Cloudflare na etapa 5.
9. Acesse o Cloudflare e habilite o proxy desativado na etapa 3.

Se você tiver algum problema na configuração e não conseguir mais acessar seu Painel, basta executar estes comandos no terminal do servidor:
`rm -f /www/server/panel/data/ssl.pl && /etc/init.d/bt restart` e em seguida este comando `bt`, escolha a opção 13

Sugiro que ao final da configuração, acesse o Cloudflare na guia VISÃO GERAL e clique em LIMPAR CACHE e depois em LIMPAR TUDO. 

Por questões de segurança, exclua do Firewall do servidor e do AAPanel as portas antigas que não serão mais utilizadas. 

Pronto! Com isso, seu servidor irá funcionar com total segurança. 
