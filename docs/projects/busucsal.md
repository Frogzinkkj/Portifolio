# BusUCSAL - Rastreamento em Tempo Real

O **BusUCSAL** é um sistema de monitoramento de transporte universitário. O projeto integra uma aplicação mobile (Android) que atua como rastreador GPS e uma API Backend que processa e armazena esses dados geoespaciais.

<div class="admonition abstract"><p class="admonition-title">Visão Geral da Solução</p><p>     O desafio era criar uma forma de saber onde o ônibus da universidade estava em tempo real.     <ul><li><strong>Mobile (Coletor):</strong> App Android nativo instalado no dispositivo do motorista.</li><li><strong>Backend (Processador):</strong> API REST Spring Boot que recebe as coordenadas.</li><li><strong>Fluxo:</strong> O app captura a geolocalização a cada 5 segundos e envia via HTTP POST para o servidor.</li></ul></p></div>

## O Aplicativo Mobile (Android Native)

Desenvolvido em Java Nativo, o app foca em eficiência de bateria e precisão. Utilize o **FusedLocationProviderClient** da Google, que é o padrão da indústria para geolocalização precisa.

### Desafio Técnico: Concorrência e UI Thread

No Android, não podemos fazer requisições de rede na Thread Principal (UI) sob risco de travar o app (ANR).
Solucionei isso criando **Threads dedicadas** para o envio de dados:

```java
// Exemplo da lógica de envio em Background Thread
private void sendLocationToServer(String busTag, double lat, double lon) {
    new Thread(() -> {
        try {
            // Construção manual do payload JSON para máxima performance
            String json = "{"
                    + "\"latitude\":" + lat + ","
                    + "\"longitude\":" + lon + ","
                    + "\"busTag\":\"" + busTag.toUpperCase() + "\","
                    + "\"timestamp\":\"" + LocalDateTime.now().toString() + "\""
                    + "}";
        
            // Envio via OkHttp
            RequestBody body = RequestBody.create(json, MediaType.get("application/json"));
            // ... execução do POST
        } catch (Exception e) {
            Log.e("Tracker", "Erro no envio", e);
        }
    }).start();
}
```


## O Backend (Spring Boot API)

A API foi construída para ser leve e receber alta frequência de atualizações. Segue o padrão **MVC (Model-View-Controller)** com arquitetura em camadas.

### Controller REST

O ponto de entrada recebe o JSON do mobile e converte automaticamente para o objeto de domínio Java.

**Java**

```
@RestController
@RequestMapping("/bus")
public class LocationController {

  private final LocationService locationService;

  // Injeção de Dependência via Construtor (Boas Práticas)
  public LocationController(LocationService locationService) {
    this.locationService = locationService;
  }

  @PostMapping("/location")
  public LocationModel saveLocation(@RequestBody LocationModel location){
    // Recebe Latitude/Longitude/Tag e persiste no banco
    return locationService.saveLocation(location);
  }
}
```

## 🛠 Tech Stack

* **Mobile:** Java (Android SDK), Google Location Services, OkHttp.
* **Backend:** Java 17, Spring Boot 3, Spring Data JPA.
* **Conceitos:** RESTful API, Geolocation, Multi-threading, Clean Code.

<a href="https://github.com/Frogzinkkj/BusUCSAL" class="md-button md-button--primary">Ver Repositório Mobile</a>
<a href="https://github.com/Frogzinkkj/BusUCSAL-Backend" class="md-button md-button--secondary"> Ver Repositório Backend</a>
