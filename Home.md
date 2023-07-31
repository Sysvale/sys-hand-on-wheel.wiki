### Props

| Nome| Descrição | Predefinição |
|--- |--- |--- |
| **service** <br /> *`required`* | `Function`<br /> Função que define o serviço (requisição definida com o axios)<br /> que será chamado quando o provider for acionado | undefined |
| **payload** <br /> | `Object`<br /> Define os parâmetros que serão passados na requisição ao <br /> acionar o provider | { } |
| **payloadResolver** <br /> | `Function`<br /> Por padrão as chaves do payload são convertidas <br /> para `snake_case` padrão usado no backend. Caso deseje manipular <br /> as informações do payload que serão enviados na requisição <br /> pode-se utilizar essa prop | (data) => convertKeysToSnakeCase(data) |
| **dataResolver** <br /> | `Function`<br /> | (data) => convertKeysToCamelCase(data) |
| **successSwalConfig** <br /> | `Object`<br /> | ( ) => SUCCESS_SWAL_DEFAULT_CONFIG |
| **errorSwalConfig** <br /> | `Object`<br /> | ( ) => ERROR_SWAL_DEFAULT_CONFIG  |
| **errorFeedbackResolver** <br /> | `Function`<br /> | null |
| **successFeedbackResolver** <br /> | `Function`<br /> | null |
| **showSuccessFeedback** <br /> | `Boolean`<br /> | false |
| **hideErrorFeedback** <br /> | `Boolean`<br /> | false |
| **immediate** <br /> | `Boolean`<br /> | false |
| **forceResetError** <br /> | `Boolean`<br /> | false |
| **initialData** <br /> | `Object`<br /> | null |

### Slots

| Nome| Descrição |
|--- |--- |
| **loading** |  |
| **failed** |  |
| **error** |  |
| **data** |  |
| **action** |  |
| **labelHelper** |  |
| **errorMessage** |  |

### Eventos

| Nome| Descrição |
|--- |--- |
| **success** | Evento emitido quando a requisição é realizada com sucesso, e retorna o `response.data` |
| **success-feedback-ok** | Evento emitido quando o `ok-button` do alerta padrão de sucesso é acionado, e retorna o `response.data` |
| **error** | Evento emitido quando ocorre um erro na requisição, e retorna o `response.error` |
| **error-feedback-ok** | Evento emitido quando o `ok-button` do alerta padrão de erro é acionado, e retorna o `response.error` |
| **error-feedback-cancel** | Evento emitido quando o `cancel-button` do alerta padrão de erro é acionado, e retorna o `response.error` |