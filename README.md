# 🦈 Sharks Predict — FRC 9199

Sistema experimental de controle preditivo baseado em matemática, física e telemetria em tempo real.

## Objetivo

Avaliar as consequências físicas de uma ação antes de executá-la. O sistema deverá autorizar, adaptar ou bloquear movimentos solicitados pelo piloto de acordo com as condições do robô.

Exemplo: o robô está em movimento e o piloto solicita a extensão do elevador. O Sharks Predict calcula o centro de massa previsto, a aceleração e a margem de estabilidade antes de liberar a ação.

## Funcionamento

1. O roboRIO coleta os dados do robô e a solicitação do piloto.
2. O motor de cálculo estima o estado físico futuro.
3. O roboRIO valida os dados e decide: LIBERADO, ADAPTAR ou BLOQUEADO.
4. O NetworkTables publica os dados, cálculos e motivos da decisão.
5. Um dashboard web apresenta as informações em tempo real.

## Dados e cálculos

- Velocidade linear e angular.
- Aceleração longitudinal e lateral.
- Inclinação do robô.
- Massa, dimensões e centro de massa.
- Altura atual e solicitada do elevador.
- Torque de tombamento e margem de estabilidade.
- Estado dos sensores e validade dos dados.

Modelo inicial simplificado, em piso plano:

- Centro de massa: `h = soma(massa_i * altura_i) / massa_total`.
- Aceleração em curva: `ac = v² / r` (quando o raio da trajetória é conhecido).
- Limite teórico de aceleração: `a_limite = g * b / h`, sendo `b` a distância horizontal até a borda de apoio na direção relevante.

Avaliar as componentes longitudinal e lateral em relação às respectivas bordas de apoio, com margem conservadora. A velocidade isolada não determina tombamento. Usar valores físicos hipotéticos apenas na simulação.

## Integração inicial

Criar o pacote `frc.robot.sharks.predict`, contendo:

- `SharksPredict.java`: coordenação e decisão.
- `PhysicsCalculator.java`: cálculos físicos.
- `RobotPhysicsModel.java`: parâmetros do modelo.
- `PredictTelemetry.java`: publicação via NetworkTables.

Integrar com `Drive.java` (`getChassisSpeeds()`), `RobotState.java` (alvos e posições simuladas), `RobotContainer.java` e `RobotComponents.java` (validar todos os pedidos de subida, manuais e presets, antes da execução).

Executar a avaliação continuamente no ciclo do robô, aproximadamente a cada 20 ms.

## NetworkTables

Publicar os seguintes tópicos propostos no caminho `/Predict/`:

| Tópico | Informação |
|---|---|
| `VelocityMps` | Velocidade atual |
| `AccelerationMps2` | Aceleração linear |
| `LateralAccelerationMps2` | Aceleração lateral |
| `ElevatorHeightM` | Altura atual |
| `RequestedHeightM` | Altura solicitada |
| `CenterOfMassZM` | Centro de massa previsto |
| `MaxAccelerationMps2` | Limite calculado |
| `StabilityMargin` | Margem estimada |
| `ElevatorAllowed` | Autorização |
| `Decision` | LIBERADO, ADAPTAR ou BLOQUEADO |
| `Reason` | Motivo da decisão |
| `DataValid` | Validade das informações |

O dashboard deve exibir os valores, gráficos em tempo real, fórmulas, estado da decisão e representação do elevador/centro de massa. Uma bridge externa é opcional; a autorização final permanece no roboRIO.

## Testes iniciais

Executar na raiz do projeto, no Linux/macOS:

```bash
./gradlew test
./gradlew simulateJava
```

No Windows, utilizar `gradlew.bat` no lugar de `./gradlew`.

| Cenário simulado | Resultado esperado |
|---|---|
| Robô parado, pedido de subida dentro dos limites | LIBERADO |
| Robô em movimento, margem suficiente | LIBERADO |
| Margem reduzida, mas recuperável | ADAPTAR; limitar aceleração e reavaliar antes de subir |
| Aceleração ou curva excede a margem física prevista | BLOQUEADO |
| Sensor inválido ou desatualizado | BLOQUEADO para novas extensões |
| Dashboard desconectado | Proteção local continua funcionando |
| Piloto cancela a solicitação | Não iniciar a subida posteriormente |

Usar RB para solicitar subida, LB para descida e D-pad para testar os presets na simulação atual. Testar também cada caminho de solicitação de subida, não apenas RB.

## Critérios de sucesso

- [ ] Cálculos corretos em testes unitários.
- [ ] Decisão atualizada em tempo real e com justificativa.
- [ ] Bloqueio efetivo da subida simulada em condições inválidas.
- [ ] Adaptação respeita os limites e só libera após nova validação.
- [ ] Dashboard recebe dados via NetworkTables.
- [ ] Proteção independente da conexão com o dashboard.

## Segurança e status

Projeto experimental, ainda não implementado nesta base. O elevador atual é apenas visual. Não utilizar o modelo simplificado como autorização de movimento físico sem calibração, validação experimental, tratamento de falhas e proteções independentes. Não realizar deploy de uma versão experimental no robô para testar tombamento.
