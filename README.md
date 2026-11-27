# Lab Extra 02 - Hospedagem de site estático com Amazon S3 e CloudFront

## Objetivo

Hospedar um site estático utilizando um bucket Amazon S3 para armazenar os arquivos e uma distribuição Amazon CloudFront para disponibilizar o conteúdo pela web.

## Arquitetura

- **Amazon S3:** armazenamento dos arquivos HTML, CSS e imagem do site.
- **Amazon CloudFront:** distribuição do conteúdo por meio de um domínio público.
- **Default root object:** configuração do `index.html` como página inicial da distribuição.

## Etapas realizadas

1. Criação de um bucket Amazon S3.
2. Upload dos arquivos HTML, CSS e imagem.
3. Criação de uma distribuição Amazon CloudFront utilizando o bucket como origem.
4. Configuração de `index.html` como Default root object.
5. Acesso e validação do site pelo domínio da distribuição.

## Solução de problema

Inicialmente, o domínio do CloudFront retornava o erro `AccessDenied` ao acessar a raiz do site.

O problema foi resolvido configurando `index.html` no campo **Default root object** da distribuição. Após a alteração, o site passou a abrir diretamente pelo domínio, sem precisar acrescentar `/index.html` ao endereço.

O campo **Origin path** permaneceu vazio, pois os arquivos estavam armazenados na raiz do bucket.

## Evidências

### 1. Arquivos no bucket S3

![Arquivos no bucket S3](images/01_s3_bucket_files.png)

### 2. Distribuição CloudFront

![Distribuição CloudFront](images/02_cloudfront_distribution.png)

### 3. Site publicado

![Site publicado pelo CloudFront](images/03_website_cloudfront.png)

## Serviços AWS utilizados

- Amazon S3
- Amazon CloudFront

## Página do projeto
Ao final da página, também adicionei 8 flashcards interativos para ajudar na revisão dos principais conceitos de Amazon S3 e CloudFront aplicados na prática.

[Visualizar página do laboratório](https://brunogacarvalho.github.io/lab-extra-02-s3-cloudfront/)

## Créditos

Laboratório complementar realizado durante a formação em Computação em Nuvem (AWS re/Start) da **Escola da Nuvem**.

- Professor: [Raphael Ohlsen](https://br.linkedin.com/in/raphael-ohlsen)
- Instituição: [Escola da Nuvem](https://escoladanuvem.org/) | [LinkedIn da Escola da Nuvem](https://www.linkedin.com/school/escola-da-nuvem/)
