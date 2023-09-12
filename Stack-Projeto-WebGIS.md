Esta página apresenta os itens previstos para serem utilizados no desenvolvimento do projeto WebGIS com tecnologias livres.
A estrutura do projeto consiste em um banco de dados para armazenamento dos dados, um servidor de mapas para gerar geoserviços no padrão OGC (Open Geospatial Consortium), uma biblioteca de mapas javascript para mostrar os dados no mapa, um framework web para desenvolvimento de todo o backend envolvido na aplicação, e linguagem de programação para criação do frontend da aplicação.
# Stack do projeto
## Banco de Dados
O banco de dados escolhido para desenvolver este projeto será o SGBD **PostgreSQL**. Ele é um sistema livre e que dipõe de uma extensão espacial chamada **PostGIS**. Com esta extensão é possível armazenar dados vetoriais (linhas, pontos ou polígonos) no banco de dados, e realizar diversas consultas e operações com os dados, pois a extensão traz uma série de função para manipular dados espaciais.
A composição **Postgres/Postgis** é amplamente utilizada pela comunidade geográfica, e possuim muito material para consulta disponível na web.
## Servidor de Mapas
Os dados armazenados no banco Postgres/Postgis não possuem um formato compatível para serem publicados na web, então é preciso uma forma de converter os dados para um formato adequado. É aqui que entra a utilização do **GEOSERVER**.
O **GEOSERVER** é um software que fornece imagens de mapas dinâmicos, a partir de dados geoespaciais armazenados em um banco de dados ou em arquivos. O GEOSERVER publica os dados em padrão OGC (WMS, WFS, WCS), sendo útil para organizar e padronizar os mapas que são disponibilizados na aplicação WebGIS.
O GEOSERVER é o software livre, também amplamente utilizado pela comunidade que desenvolve aplicações webgis com tecnologias livres, dispondo de bastante material para consulta.
## Biblioteca para Mapeamento
Para que os dos publicados com o GEOSERVER sejam integrados em uma aplicação WebGIS, é utilizado uma biblioteca javascript de mapas. 
A opção escolhida para esta aplicação é a **Leaflet**. A biblioteca para mapeamento **Leaflet** é um conjunto de funções e classes que permitem criar e manipular mapas interativos. Ela é a responsável por permitir executar ações de zoom e navegação no mapa, criar marcadores e pop-ups.
A biblioteca Leaflet é conhecida no meio geográfico por ser leve, em relação ao custo computacional, e por ter uma grande comunidade de colaboração.
## Framework Web
A proposta é que a aplicação webgis seja desenvolvida em Python, e dentre os frameworks disponíveis optou pelo **Django**. A escolha pelo Django se deve ao fato de ser um framework já consolidado e com uma ampla comunidade de apoio. Além disso o Django pois uma extensão chamada **GeoDjango** que oferece uma série de recursos que facilitam o trabalho com dados espaciais:
* modelo espacial, que prmite armazenar e manipular geometrias e rasters em um banco de dados geoespacial, como postgis;
* api de consulta espacial, que permite realizar operações geoespaciais, como intersecção, distância, buffer, etc, utilizando código python;
* interface de administração espacial, que permite visualizar e editar os dados usando um mapa interativo, baseado na biblioteca openlayers;
* conjunto de utilitários espaiais, que facilitam a conversão, a validação, a serialiação e a codificação de dados geoespaciais.
O Django em si, já traz consigo também:
* sistema de templates;
* sitema de autenticação;
* ORM (Object-relational mapper) para interagir com banco de dados utilizando código python;
* interface de administração que permite gerenciar os dados da aplicação;
* segurança integrada, que protege a aplicação contra ataques comuns na web.
## Front-End
Para desenvolver o front-end da aplicação serão utilizados as linguagem de marcação **HTML** e **CSS**, e linguagem **JavaScript**.
## Versionamento
Para versionamento será utilizado o **Git** e **GitHub**.