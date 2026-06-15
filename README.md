O MauiAppTempoAgora é uma aplicação desenvolvida em .NET MAUI que permite consultar informações meteorológicas em tempo real de cidades localizadas em qualquer região do mundo. Além da exibição dos dados climáticos, o aplicativo integra um mapa interativo para visualização de fenômenos meteorológicos, proporcionando uma experiência mais completa ao usuário.

O projeto utiliza serviços de geolocalização do dispositivo, consumo de APIs externas e integração de conteúdo web diretamente na interface da aplicação.

# Funcionamento

A aplicação oferece duas formas de consulta das condições climáticas:

Pesquisa por Cidade

O usuário pode informar o nome de uma cidade no campo de pesquisa e, ao pressionar o botão "Pesquisar", o sistema realiza uma consulta ao serviço meteorológico para recuperar as informações atualizadas da localidade informada.

Utilização da Localização Atual

Também é possível obter automaticamente os dados meteorológicos da região onde o dispositivo se encontra.

Para isso, o aplicativo utiliza os recursos de geolocalização disponíveis no .NET MAUI, capturando as coordenadas geográficas do dispositivo através da API Geolocation. Em seguida, é realizado o processo de geocodificação reversa, convertendo latitude e longitude em informações de localização compreensíveis ao usuário.

Após identificar a cidade, o sistema executa a consulta meteorológica automaticamente.

Consulta de Dados Meteorológicos

Independentemente da forma de pesquisa escolhida, a aplicação realiza uma requisição HTTP para o serviço do OpenWeatherMap, responsável por fornecer os dados climáticos atualizados.

Entre as informações exibidas ao usuário estão:

Temperatura atual;
Sensação térmica;
Temperatura mínima;
Temperatura máxima;
Umidade relativa do ar;
Visibilidade;
Condições climáticas gerais;
Outros indicadores meteorológicos disponibilizados pela API.
Integração com Mapa Interativo

Um dos principais diferenciais do projeto é a integração com o mapa meteorológico da Windy.

Após cada consulta, a aplicação atualiza automaticamente um componente WebView, carregando um mapa centrado nas coordenadas da cidade pesquisada. Dessa forma, o usuário pode visualizar informações complementares, como:

Intensidade dos ventos;
Temperaturas em diferentes regiões;
Precipitação;
Outras camadas meteorológicas disponíveis na plataforma.

Essa integração permite combinar dados numéricos e representação visual em uma única interface.

# Conceitos Aplicados

Durante o desenvolvimento deste projeto foram utilizados os seguintes conceitos:

Desenvolvimento de aplicações móveis multiplataforma utilizando .NET MAUI;
Consumo de APIs REST através de requisições HTTP;
Desserialização de dados recebidos em formato JSON;
Utilização dos recursos de geolocalização do dispositivo;
Implementação de geocodificação e geocodificação reversa;
Manipulação de permissões de acesso aos recursos do dispositivo;
Integração de conteúdo web por meio do componente WebView;
Atualização dinâmica da interface com dados obtidos de serviços externos;
Utilização de serviços assíncronos para consultas remotas.
Objetivo de Aprendizagem

Durante o desenvolvimento foram explorados conceitos importantes como utilização da API de Geolocation do .NET MAUI, consumo de serviços web, manipulação de permissões do sistema operacional e incorporação de conteúdo web através de componentes WebView.

Além disso, foi necessário realizar configurações específicas no arquivo AndroidManifest.xml, incluindo permissões de acesso à localização do dispositivo, permitindo que a aplicação pudesse utilizar os recursos de GPS disponíveis no sistema operacional.
