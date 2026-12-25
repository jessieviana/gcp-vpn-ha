# VPN de alta disponibilidade no Google Cloud

Laboratório da trilha Associate Cloud Engineer. Conectei uma rede que simula um ambiente local a uma VPC na nuvem, com túneis IPsec e BGP, e testei a queda de um túnel.

## Ambiente

```mermaid
flowchart LR
    subgraph on-prem
        A[on-prem-instance1<br>us-east1]
    end
    subgraph vpc-demo
        B[vpc-demo-instance1<br>us-east1]
        C[vpc-demo-instance2<br>europe-west4]
    end
    A <-->|túnel 0| B
    A <-->|túnel 1| B
    B --- C
```

## Túneis

São dois em cada gateway, todos estabelecidos.

![Lista de túneis](imagens/01-tuneis.png)
![Túneis ativos](imagens/02-tunel-ativo.png)

A rede local alcança a VPC pelo IP interno:

![Ping pela VPN](imagens/03-ping-vpn.png)

## Roteamento global

Com roteamento regional, a VM na Europa não responde:

![Falha no modo regional](imagens/04-regional-falha.png)

```bash
gcloud compute networks update vpc-demo --bgp-routing-mode GLOBAL
```

![Ping no modo global](imagens/05-global-ok.png)

## Teste de falha

Apaguei um túnel de propósito:

```bash
gcloud compute vpn-tunnels delete vpc-demo-tunnel0 --region us-east1
```

![Túnel sem handshake](imagens/06-tunel-caiu.png)

O ping continuou respondendo pelo segundo túnel:

![Ping após a falha](imagens/07-failover.png)

## O que melhoraria

- Usar uma chave pré-compartilhada forte e aleatória. No lab, ficou o texto de exemplo `[SHARED_SECRET]`.
- Restringir a origem do SSH, liberado para qualquer endereço nas duas redes.

---

Baseado no lab "Configurar a VPN de alta disponibilidade do Google Cloud", do Google Skills.
