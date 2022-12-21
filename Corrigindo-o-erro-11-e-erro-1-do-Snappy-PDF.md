Esta solução serviu para o Snappy PDF utilizado no Laravel 8 e CentOS 7.
Perdi horas de trabalho para encontrar a solução para dois problemas no Snappy PDF ao executar no servidor CentOS 7, reportados em issues no repositório do barryvdh:

The process has been signaled with signal "11" - https://github.com/barryvdh/laravel-snappy/issues/31
The exit status code '1' says something went wrong - https://github.com/barryvdh/laravel-snappy/issues/57

A solução que adotei foi a seguinte:

0 - No terminal do seu servidor CentOS, instale os arquivos:

yum -y install xorg-x11-fonts-75dpi \ xorg-x11-fonts-Type1 && rpm -Uvh https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6-1/wkhtmltox-0.12.6-1.centos7.x86_64.rpm

1 - Instale o plugin

`sudo apt-get install wkhtmltopdf`

2 - Mova os binários **wkhtmltopdf **e **wkhtmltoimage ** da pasta usr/bin para usr/local/bin, para que o browser consiga acessar. O comando também adiciona a extensão .sh aos arquivos, para torná-los executáveis:

`sudo cp /usr/bin/wkhtmltopdf /usr/local/bin/wkhtmltopdf.sh`
`sudo cp /usr/bin/wkhtmltoimage /usr/local/bin/wkhtmltoimage.sh`

3 - Dê as permissões ao arquivo:
`sudo chmod a+x /usr/local/bin/wkhtmltopdf.sh`
`sudo chmod a+x /usr/local/bin/wkhtmltoimage.sh`

4 - Edite o arquivo snappy.php da pasta /config do Laravel e deixe como abaixo. No caso eu adicionei também paginação no rodapé do arquivo.

`'pdf' => [`
        `'enabled' => true,`
        `'binary'  => env('WKHTML_PDF_BINARY', '/usr/local/bin/wkhtmltopdf'),`
        `'timeout' => false,`
        `'options' => [`
            `'page-size' => 'A4',`
            `'footer-right' => 'Página [page] de [topage]',`
            `'footer-font-size' => 12,`
        `],`
        `'env'     => [],`
    `],`

    `'image' => [`
        `'enabled' => true,`
        `'binary'  => env('WKHTML_IMG_BINARY', '/usr/local/bin/wkhtmltoimage'),`
        `'timeout' => false,`
        `'env'     => [],`
`],`

5 - Execute o comando abaixo para refazer o cache do Laravel
`php artisan optimize`