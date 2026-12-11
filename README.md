# Лабораторная работа №1. Построение топологии и базовая настройка сети

## 1. Цель работы

Развернуть лабораторную сетевую инфраструктуру на базе Arista vEOS в PNETLab, построить топологию Clos (2 Spine + 3 Leaf), выполнить базовую настройку сетевых устройств и подготовить адресное пространство для дальнейшего изучения технологий проектирования сетей ЦОД.

В рамках работы выполнено:

- Создание топологии из двух Spine и трёх Leaf-коммутаторов.
- Настройка Loopback-интерфейсов.
- Настройка L3 P2P-соединений между Spine и Leaf.
- Настройка клиентских VLAN и SVI.
- Подключение и адресация конечных устройств.
- Проверка IP-связности между непосредственно подключёнными устройствами и клиентами.

## 2. Топология

Лабораторная топология построена по принципу Clos:

- 2 Spine-коммутатора;
- 3 Leaf-коммутатора;
- 4 конечных клиента.

Каждый Leaf подключён к обоим Spine, что обеспечивает наличие двух независимых путей в Underlay.

### Состав оборудования

| Устройство | Тип | Количество |
|---|---|---:|
| Spine1, Spine2 | Arista vEOS | 2 |
| Leaf3, Leaf4, Leaf5 | Arista vEOS | 3 |
| Client1–Client4 | VPCS | 4 |

## 3. Адресный план

Для адресации используется отдельное адресное пространство для Loopback, P2P-соединений и клиентских сетей.

| Назначение | Адресный диапазон | Маска |
|---|---|---|
| Lo1 — Spine | 10.0.0.0/16 | /32 |
| Lo2 — Leaf | 10.1.0.0/16 | /32 |
| P2P Underlay | 10.2.0.0/16 | /31 |
| Резерв | 10.3.0.0/16 | — |
| Services | 10.4.0.0/16 | VLSM |

### 3.1. Loopback-адреса

**Lo1 — Spine**

| Устройство | Интерфейс | IP-адрес |
|---|---|---|
| Spine1 | Loopback1 | 10.0.1.0/32 |
| Spine2 | Loopback1 | 10.0.2.0/32 |

**Lo2 — Leaf**

| Устройство | Интерфейс | IP-адрес |
|---|---|---|
| Leaf3 | Loopback2 | 10.1.0.3/32 |
| Leaf4 | Loopback2 | 10.1.0.4/32 |
| Leaf5 | Loopback2 | 10.1.0.5/32 |

Loopback-интерфейсы предназначены для использования в качестве стабильных логических адресов устройств при дальнейшей настройке протоколов маршрутизации и сетевых сервисов.

### 3.2. P2P-соединения Underlay

Для соединений между Spine и Leaf используется адресное пространство 10.2.0.0/16 с маской /31.

| Соединение | Интерфейс Spine | IP Spine | Интерфейс Leaf | IP Leaf | Подсеть |
|---|---|---|---|---|---|
| Spine1 — Leaf3 | Eth1 | 10.2.1.0/31 | Eth1 | 10.2.1.1/31 | 10.2.1.0/31 |
| Spine2 — Leaf3 | Eth1 | 10.2.2.0/31 | Eth2 | 10.2.2.1/31 | 10.2.2.0/31 |
| Spine1 — Leaf4 | Eth2 | 10.2.1.2/31 | Eth1 | 10.2.1.3/31 | 10.2.1.2/31 |
| Spine2 — Leaf4 | Eth2 | 10.2.2.2/31 | Eth2 | 10.2.2.3/31 | 10.2.2.2/31 |
| Spine1 — Leaf5 | Eth3 | 10.2.1.4/31 | Eth1 | 10.2.1.5/31 | 10.2.1.4/31 |
| Spine2 — Leaf5 | Eth3 | 10.2.2.4/31 | Eth2 | 10.2.2.5/31 | 10.2.2.4/31 |

Маска /31 позволяет использовать оба адреса подсети для конечных точек P2P-соединения, не выделяя отдельный адрес сети и broadcast.

### 3.3. Клиентские VLAN и SVI

Для клиентских сегментов выделены отдельные сети /24 из диапазона Services.

| Устройство | VLAN | Подсеть | SVI / Gateway |
|---|---:|---|---|
| Leaf3 | 103 | 10.4.3.0/24 | 10.4.3.1/24 |
| Leaf4 | 104 | 10.4.4.0/24 | 10.4.4.1/24 |
| Leaf5 | 105 | 10.4.5.0/24 | 10.4.5.1/24 |

### 3.4. Адреса конечных клиентов

| Клиент | Подключение | VLAN | IP-адрес | Маска | Gateway |
|---|---|---:|---|---|---|
| Client1 | Leaf3 Eth3 | 103 | 10.4.3.11 | /24 | 10.4.3.1 |
| Client2 | Leaf4 Eth3 | 104 | 10.4.4.11 | /24 | 10.4.4.1 |
| Client3 | Leaf5 Eth3 | 105 | 10.4.5.11 | /24 | 10.4.5.1 |
| Client4 | Leaf5 Eth4 | 105 | 10.4.5.12 | /24 | 10.4.5.1 |

## 4. Конфигурация сетевых устройств

### 4.1. Spine1

```text
configure
hostname Spine1
ip routing

interface Loopback1
   ip address 10.0.1.0/32
   no shutdown

interface Ethernet1
   no switchport
   ip address 10.2.1.0/31
   no shutdown

interface Ethernet2
   no switchport
   ip address 10.2.1.2/31
   no shutdown

interface Ethernet3
   no switchport
   ip address 10.2.1.4/31
   no shutdown

end
write memory
```

### 4.2. Spine2

```text
configure
hostname Spine2
ip routing

interface Loopback1
   ip address 10.0.2.0/32
   no shutdown

interface Ethernet1
   no switchport
   ip address 10.2.2.0/31
   no shutdown

interface Ethernet2
   no switchport
   ip address 10.2.2.2/31
   no shutdown

interface Ethernet3
   no switchport
   ip address 10.2.2.4/31
   no shutdown

end
write memory
```

### 4.3. Leaf3

```text
configure
hostname Leaf3
ip routing

interface Loopback2
   ip address 10.1.0.3/32
   no shutdown

interface Ethernet1
   no switchport
   ip address 10.2.1.1/31
   no shutdown

interface Ethernet2
   no switchport
   ip address 10.2.2.1/31
   no shutdown

vlan 103
   name VLAN103

interface Vlan103
   no shutdown
   ip address 10.4.3.1/24

interface Ethernet3
   no shutdown
   switchport mode access
   switchport access vlan 103

end
write memory
```

### 4.4. Leaf4

```text
configure
hostname Leaf4
ip routing

interface Loopback2
   ip address 10.1.0.4/32
   no shutdown

interface Ethernet1
   no switchport
   ip address 10.2.1.3/31
   no shutdown

interface Ethernet2
   no switchport
   ip address 10.2.2.3/31
   no shutdown

vlan 104
   name VLAN104

interface Vlan104
   no shutdown
   ip address 10.4.4.1/24

interface Ethernet3
   no shutdown
   switchport mode access
   switchport access vlan 104

end
write memory
```

### 4.5. Leaf5

```text
configure
hostname Leaf5
ip routing

interface Loopback2
   ip address 10.1.0.5/32
   no shutdown

interface Ethernet1
   no switchport
   ip address 10.2.1.5/31
   no shutdown

interface Ethernet2
   no switchport
   ip address 10.2.2.5/31
   no shutdown

vlan 105
   name VLAN105

interface Vlan105
   no shutdown
   ip address 10.4.5.1/24

interface Ethernet3-4
   no shutdown
   switchport mode access
   switchport access vlan 105

end
write memory
```

## 5. Конфигурация конечных клиентов

### Client1

```text
set pcname Clt1
ip 10.4.3.11/24 10.4.3.1
save
```

### Client2

```text
set pcname Clt2
ip 10.4.4.11/24 10.4.4.1
save
```

### Client3

```text
set pcname Clt3
ip 10.4.5.11/24 10.4.5.1
save
```

### Client4

```text
set pcname Clt4
ip 10.4.5.12/24 10.4.5.1
save
```

## 6. Проверка работоспособности

После настройки проверена работоспособность интерфейсов, наличие непосредственно подключённых маршрутов и доступность клиентских шлюзов.

Используемые команды проверки на Arista EOS:

```text
show ip interface brief
show interfaces status
show ip route
show running-config
```

Проверка IP-связности:

- Между Spine и непосредственно подключёнными Leaf по P2P-адресам.
- Между клиентами и их шлюзами SVI.
- Между Client3 и Client4 в одной VLAN 105.

Пример проверки с клиента:

```text
ping 10.4.3.1
```

Пример проверки P2P-соединения:

```text
ping 10.2.1.1
```

## 7. Особенности настройки и полученный опыт

### 7.1. Перевод физических интерфейсов в L3-режим

При первоначальной настройке P2P-интерфейсов обнаружено, что назначение IP-адреса физическому Ethernet-интерфейсу без предварительного перевода в L3-режим не обеспечивало ожидаемого результата.

Для решения проблемы использована команда:

```text
no switchport
```

Она переводит физический интерфейс из режима L2-коммутации в режим L3-маршрутизации.

После этого в таблице маршрутизации появились Connected-маршруты для P2P-подсетей.

### 7.2. Включение IP-маршрутизации

Для обеспечения маршрутизации на устройствах используется глобальная команда:

```text
ip routing
```

Она включает IP-маршрутизацию между непосредственно подключёнными и впоследствии изученными сетями.

Важно различать:
- `no switchport` — настройка режима конкретного физического интерфейса;
- `ip routing` — включение маршрутизации на устройстве.

## 8. Результат работы

В результате выполнена базовая настройка лабораторной топологии Clos на базе Arista vEOS в PNETLab.

Подготовлена адресная инфраструктура, включающая:

- Loopback-интерфейсы Spine и Leaf;
- шесть P2P-соединений Underlay с маской /31;
- три клиентских VLAN с SVI-шлюзами /24;
- четыре конечных клиента.

Лабораторная среда подготовлена для дальнейшего изучения динамической маршрутизации, построения Underlay и Overlay, а также технологий VXLAN EVPN.
