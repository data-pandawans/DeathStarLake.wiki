
## Implementação

A estrutura de diretórios do Data Lake foi projetada para otimizar a organização, o fluxo e a segurança dos dados. Ela reflete as diferentes etapas de um pipeline de dados padrão, desde a coleta dos dados brutos até a sua utilização por aplicações.

1. **Dados Brutos**: Os dados são coletados de diversas fontes e inicialmente armazenados na pasta `/RAW`. Aqui, cada subdiretório representa uma fonte ou categoria de dados.

2. **Desenvolvimento**: A pasta `/DEV` é onde cada desenvolvedor tem seu espaço de trabalho individual. Isso permite que os desenvolvedores manipulem os dados sem interferir uns nos trabalhos dos outros.

3. **Staging (Ajustes)**: Depois que os dados são processados e limpos, eles são movidos para a pasta `/STAGING`. Aqui, os dados podem ser transformados em um formato mais adequado para análise ou outras operações.

4. **Dados Verificados**: Uma vez que os dados foram verificados para precisão e integridade, eles são movidos para a pasta `/TRUSTED`. Aqui, os dados estão prontos para serem usados em análises e relatórios.

5. **Dados Sensíveis**: A pasta `/SENSITIVE` é usada para armazenar dados que requerem níveis adicionais de segurança e privacidade. O acesso a esta pasta deve ser estritamente controlado.

6. **Aplicações**: A pasta `/APPLICATIONS` é onde estão armazenados scripts e consultas que são usados pelas aplicações para interagir com os dados.

Ao seguir esta estrutura de diretórios, podemos garantir que os dados sejam mantidos de maneira organizada e segura, e que cada passo do pipeline de dados seja claramente definido.


## Estrutura de Diretórios

```
/
├── DEV/
│ ├── desenvolvedor_1/
│ ├── desenvolvedor_2/
│ └── desenvolvedor_3/
├── RAW/
│ ├── films/
│ ├── people/
│ ├── planets/
│ ├── species/
│ ├── starships/
│ └── vehicles/
├── STAGING/
│ ├── ...
├── TRUSTED/
│ ├── ...
├── SENSITIVE/
│ ├── ...
└── APPLICATIONS/
├── power_bi/
├── tableau/
│ ├── ...
```
---
### Descrição dos Diretórios

- `/root`: A raiz do data lake. Todas as outras pastas são subpastas deste diretório.

- `/DEV`: Este diretório é dedicado ao desenvolvimento.
  - `/desenvolvedor_1`, `/desenvolvedor_2`, `/desenvolvedor_3`, ...: Estes são espaços de trabalho individuais para cada desenvolvedor.

- `/RAW`: Este diretório contém os dados brutos.
  - `/films`, `/people`, `/planets`, ...: Cada subdiretório representa uma categoria de dados.

- `/STAGING`: Este diretório contém dados que foram processados de alguma forma.

- `/TRUSTED`: Este diretório contém dados que foram verificados e podem ser usados para análises ou relatórios confiáveis.

- `/SENSITIVE`: Diretório para dados sensíveis que requerem níveis adicionais de segurança ou privacidade.

- `/APPLICATIONS`: Diretório para aplicações que interagem com os dados.
  - `/power_bi`: Contém scripts ou consultas relacionadas ao uso do Power BI.
  - `/tableau`: Contém os arquivos de trabalho do Tableau.
  - `/...`: Outras aplicações de projeto.

---
**atualizado em: julho de 2023**

**[viniciusgribas](github.com/viniciusgribas)**