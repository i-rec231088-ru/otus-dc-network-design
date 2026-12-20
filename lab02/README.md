# Лабораторная работа №2. Underlay. OSPF

## Цель работы

Настроить протокол динамической маршрутизации OSPF в Underlay-сети для обеспечения IP-связности между всеми сетевыми устройствами.

## 1. Описание стенда

В качестве лабораторного стенда используется топология Clos (Spine-Leaf), построенная на базе виртуальных коммутаторов Arista vEOS в PNETLab.

Состав стенда:

- 2 Spine-коммутатора: Spine1, Spine2.
- 3 Leaf-коммутатора: Leaf3, Leaf4, Leaf5.
- 4 клиентских устройства VPCS: Clt1, Clt2, Clt3, Clt4.

Каждый Leaf-коммутатор имеет два независимых соединения с Spine-коммутаторами. Для Underlay используются маршрутизируемые соединения Ethernet с адресацией IPv4 /31.

В качестве протокола динамической маршрутизации используется OSPF, область маршрутизации — Area 0.

### 1.1. Схема сети

```mermaid
flowchart TB
    S1["Spine1<br/>Lo1: 10.0.1.0/32"]
    S2["Spine2<br/>Lo1: 10.0.2.0/32"]

    L3["Leaf3<br/>Lo2: 10.1.0.3/32"]
    L4["Leaf4<br/>Lo2: 10.1.0.4/32"]
    L5["Leaf5<br/>Lo2: 10.1.0.5/32"]

    C1["Clt1<br/>10.4.3.11/24"]
    C2["Clt2<br/>10.4.4.11/24"]
    C3["Clt3<br/>10.4.5.11/24"]
    C4["Clt4<br/>10.4.5.12/24"]

    S1 --- L3
    S1 --- L4
    S1 --- L5

    S2 --- L3
    S2 --- L4
    S2 --- L5

    L3 --- C1
    L4 --- C2
    L5 --- C3
    L5 --- C4
```

## 2. План адресации

### 2.1. Loopback-интерфейсы

Loopback-интерфейсы используются для идентификации маршрутизаторов в OSPF и обеспечивают стабильные адреса, не зависящие от состояния физических соединений.

| Устройство | Интерфейс | IP-адрес |
|---|---|---|
| Spine1 | Loopback1 | 10.0.1.0/32 |
| Spine2 | Loopback1 | 10.0.2.0/32 |
| Leaf3 | Loopback2 | 10.1.0.3/32 |
| Leaf4 | Loopback2 | 10.1.0.4/32 |
| Leaf5 | Loopback2 | 10.1.0.5/32 |

### 2.2. Underlay-соединения Spine-Leaf

Для соединений между Spine и Leaf используются point-to-point каналы с маской /31.

| Соединение | Интерфейс Spine | IP Spine | Интерфейс Leaf | IP Leaf | Подсеть |
|---|---|---|---|---|---|
| Spine1 — Leaf3 | Ethernet1 | 10.2.1.0/31 | Ethernet1 | 10.2.1.1/31 | 10.2.1.0/31 |
| Spine2 — Leaf3 | Ethernet1 | 10.2.2.0/31 | Ethernet2 | 10.2.2.1/31 | 10.2.2.0/31 |
| Spine1 — Leaf4 | Ethernet2 | 10.2.1.2/31 | Ethernet1 | 10.2.1.3/31 | 10.2.1.2/31 |
| Spine2 — Leaf4 | Ethernet2 | 10.2.2.2/31 | Ethernet2 | 10.2.2.3/31 | 10.2.2.2/31 |
| Spine1 — Leaf5 | Ethernet3 | 10.2.1.4/31 | Ethernet1 | 10.2.1.5/31 | 10.2.1.4/31 |
| Spine2 — Leaf5 | Ethernet3 | 10.2.2.4/31 | Ethernet2 | 10.2.2.5/31 | 10.2.2.4/31 |

### 2.3. Клиентские сети

| Устройство | VLAN | Подсеть | Шлюз (SVI) |
|---|---:|---|---|
| Leaf3 | 103 | 10.4.3.0/24 | 10.4.3.1 |
| Leaf4 | 104 | 10.4.4.0/24 | 10.4.4.1 |
| Leaf5 | 105 | 10.4.5.0/24 | 10.4.5.1 |

| Клиент | Подключение | IP-адрес | Шлюз |
|---|---|---|---|
| Clt1 | Leaf3 Ethernet3 | 10.4.3.11/24 | 10.4.3.1 |
| Clt2 | Leaf4 Ethernet3 | 10.4.4.11/24 | 10.4.4.1 |
| Clt3 | Leaf5 Ethernet3 | 10.4.5.11/24 | 10.4.5.1 |
| Clt4 | Leaf5 Ethernet4 | 10.4.5.12/24 | 10.4.5.1 |

## 3. Настройка OSPF

Для Underlay-сети выбран OSPF с одним backbone-участком — Area 0.

OSPF включается непосредственно на интерфейсах с помощью команды:

```eos
ip ospf area 0
```

На физических соединениях Spine-Leaf дополнительно задаётся тип сети point-to-point:

```eos
ip ospf network point-to-point
```

Это соответствует топологии соединений, в которой между двумя маршрутизаторами существует отдельный прямой канал.

Для всех устройств задан уникальный Router ID, совпадающий с адресом соответствующего Loopback-интерфейса.

### 3.1. Spine1

```eos
configure
spanning-tree mode mstp
interface ethernet 1-3
mtu 9194
exit
router ospf 1
router-id 10.0.1.0
interface ethernet 1-3
ip ospf area 0
ip ospf network point-to-point
interface lo 1
ip ospf area 0
end
wr memory
```

### 3.2. Spine2

```eos
configure
interface ethernet 1-3
mtu 9194
exit
router ospf 1
router-id 10.0.2.0
interface ethernet 1-3
ip ospf area 0
ip ospf network point-to-point
interface lo 1
ip ospf area 0
end
wr memory
```

### 3.3. Leaf3

```eos
configure
spanning-tree mode mstp
interface ethernet 1-2
mtu 9194
exit
router ospf 1
router-id 10.1.0.3
interface ethernet 1-2
ip ospf area 0
ip ospf network point-to-point
interface lo 2
ip ospf area 0
interface vlan 103
ip ospf area 0
end
wr memory
```

### 3.4. Leaf4

```eos
configure
spanning-tree mode mstp
interface ethernet 1-2
mtu 9194
exit
router ospf 1
router-id 10.1.0.4
interface ethernet 1-2
ip ospf area 0
ip ospf network point-to-point
interface lo 2
ip ospf area 0
interface vlan 104
ip ospf area 0
end
wr memory
```

### 3.5. Leaf5

```eos
configure
spanning-tree mode mstp
interface ethernet 1-2
mtu 9194
exit
router ospf 1
router-id 10.1.0.5
interface ethernet 1-2
ip ospf area 0
ip ospf network point-to-point
interface lo 2
ip ospf area 0
interface vlan 105
ip ospf area 0
end
wr memory
```

## 4. Проверка работы OSPF

После настройки OSPF выполнена проверка состояния соседств и таблиц маршрутизации на Spine-коммутаторах.

### 4.1. Проверка OSPF-соседств

На Spine1 установлены три соседства с Leaf-коммутаторами. Все соседства находятся в состоянии `FULL`.

```text
Spine1# show ip ospf neighbor

Neighbor ID     Instance VRF      Pri State                  Dead Time   Address         Interface
10.1.0.4        1        default  0   FULL                   00:00:33    10.2.1.3        Ethernet2
10.1.0.3        1        default  0   FULL                   00:00:36    10.2.1.1        Ethernet1
10.1.0.5        1        default  0   FULL                   00:00:35    10.2.1.5        Ethernet3
```

На Spine2 также установлены три соседства с Leaf-коммутаторами. Все соседства находятся в состоянии `FULL`.

```text
Spine2# show ip ospf neighbor

Neighbor ID     Instance VRF      Pri State                  Dead Time   Address         Interface
10.1.0.4        1        default  0   FULL                   00:00:35    10.2.2.3        Ethernet2
10.1.0.3        1        default  0   FULL                   00:00:37    10.2.2.1        Ethernet1
10.1.0.5        1        default  0   FULL                   00:00:29    10.2.2.5        Ethernet3
```

Таким образом, на каждом Spine установлено по три полноценных OSPF-соседства.

### 4.2. Проверка таблицы маршрутизации Spine1

В таблице маршрутизации Spine1 присутствуют:

- Connected-маршруты к собственному Loopback и непосредственно подключённым P2P-сетям.
- OSPF-маршруты к Loopback-интерфейсам остальных маршрутизаторов.
- OSPF-маршруты к P2P-сетям второй группы Underlay-соединений.
- OSPF-маршруты ко всем трём клиентским подсетям.

Пример изученных маршрутов:

```text
Spine1# show ip route

C        10.0.1.0/32
           directly connected, Loopback1

O        10.0.2.0/32 [110/30]
           via 10.2.1.1, Ethernet1
           via 10.2.1.3, Ethernet2
           via 10.2.1.5, Ethernet3

O        10.1.0.3/32 [110/20]
           via 10.2.1.1, Ethernet1

O        10.1.0.4/32 [110/20]
           via 10.2.1.3, Ethernet2

O        10.1.0.5/32 [110/20]
           via 10.2.1.5, Ethernet3

C        10.2.1.0/31
           directly connected, Ethernet1

C        10.2.1.2/31
           directly connected, Ethernet2

C        10.2.1.4/31
           directly connected, Ethernet3

O        10.2.2.0/31 [110/20]
           via 10.2.1.1, Ethernet1

O        10.2.2.2/31 [110/20]
           via 10.2.1.3, Ethernet2

O        10.2.2.4/31 [110/20]
           via 10.2.1.5, Ethernet3

O        10.4.3.0/24 [110/20]
           via 10.2.1.1, Ethernet1

O        10.4.4.0/24 [110/20]
           via 10.2.1.3, Ethernet2

O        10.4.5.0/24 [110/20]
           via 10.2.1.5, Ethernet3
```

Отдельно стоит отметить маршрут к Loopback Spine2 (`10.0.2.0/32`): он установлен через три равнозначных next-hop. Это подтверждает работу ECMP (Equal-Cost Multi-Path) в Underlay.

### 4.3. Проверка таблицы маршрутизации Spine2

На Spine2 также присутствуют маршруты ко всем удалённым Loopback, P2P-сетям и клиентским подсетям.

```text
Spine2# show ip route

O        10.0.1.0/32 [110/30]
           via 10.2.2.1, Ethernet1
           via 10.2.2.3, Ethernet2
           via 10.2.2.5, Ethernet3

C        10.0.2.0/32
           directly connected, Loopback1

O        10.1.0.3/32 [110/20]
           via 10.2.2.1, Ethernet1

O        10.1.0.4/32 [110/20]
           via 10.2.2.3, Ethernet2

O        10.1.0.5/32 [110/20]
           via 10.2.2.5, Ethernet3

O        10.2.1.0/31 [110/20]
           via 10.2.2.1, Ethernet1

O        10.2.1.2/31 [110/20]
           via 10.2.2.3, Ethernet2

O        10.2.1.4/31 [110/20]
           via 10.2.2.5, Ethernet3

C        10.2.2.0/31
           directly connected, Ethernet1

C        10.2.2.2/31
           directly connected, Ethernet2

C        10.2.2.4/31
           directly connected, Ethernet3

O        10.4.3.0/24 [110/20]
           via 10.2.2.1, Ethernet1

O        10.4.4.0/24 [110/20]
           via 10.2.2.3, Ethernet2

O        10.4.5.0/24 [110/20]
           via 10.2.2.5, Ethernet3
```

Результаты подтверждают, что оба Spine получают маршруты ко всем удалённым сетям через OSPF.

## 5. Проверка IP-связности

После проверки OSPF-соседств и таблиц маршрутизации выполнены ICMP-проверки с клиентских устройств VPCS.

### 5.1. Проверка доступности Loopback Spine2

Источник: Clt2 (10.4.4.11).

Назначение: Loopback1 Spine2 (10.0.2.0).

```text
Clt2> ping 10.0.2.0

84 bytes from 10.0.2.0 icmp_seq=1 ttl=63 time=18.824 ms
84 bytes from 10.0.2.0 icmp_seq=2 ttl=63 time=7.367 ms
84 bytes from 10.0.2.0 icmp_seq=3 ttl=63 time=7.952 ms
84 bytes from 10.0.2.0 icmp_seq=4 ttl=63 time=7.923 ms
84 bytes from 10.0.2.0 icmp_seq=5 ttl=63 time=6.530 ms
```

Результат: все 5 ICMP-запросов получили ответы.

### 5.2. Проверка связи между клиентами разных VLAN

Источник: Clt2 (10.4.4.11).

Назначение: Clt3 (10.4.5.11).

```text
Clt2> ping 10.4.5.11

84 bytes from 10.4.5.11 icmp_seq=1 ttl=61 time=22.629 ms
84 bytes from 10.4.5.11 icmp_seq=2 ttl=61 time=16.237 ms
84 bytes from 10.4.5.11 icmp_seq=3 ttl=61 time=11.975 ms
84 bytes from 10.4.5.11 icmp_seq=4 ttl=61 time=14.896 ms
84 bytes from 10.4.5.11 icmp_seq=5 ttl=61 time=13.411 ms
```

Результат: все 5 ICMP-запросов получили ответы. Подтверждена IP-связность между VLAN 104 и VLAN 105.

### 5.3. Проверка доступности P2P-интерфейса Spine1

Источник: Clt4 (10.4.5.12).

Назначение: интерфейс Spine1 Ethernet1 (10.2.1.0).

```text
Clt4> ping 10.2.1.0

84 bytes from 10.2.1.0 icmp_seq=1 ttl=63 time=9.710 ms
84 bytes from 10.2.1.0 icmp_seq=2 ttl=63 time=7.649 ms
84 bytes from 10.2.1.0 icmp_seq=3 ttl=63 time=7.986 ms
84 bytes from 10.2.1.0 icmp_seq=4 ttl=63 time=7.517 ms
84 bytes from 10.2.1.0 icmp_seq=5 ttl=63 time=6.576 ms
```

Результат: все 5 ICMP-запросов получили ответы.

### 5.4. Проверка связи между клиентами разных VLAN

Источник: Clt4 (10.4.5.12).

Назначение: Clt1 (10.4.3.11).

```text
Clt4> ping 10.4.3.11

84 bytes from 10.4.3.11 icmp_seq=1 ttl=61 time=38.776 ms
84 bytes from 10.4.3.11 icmp_seq=2 ttl=61 time=14.155 ms
84 bytes from 10.4.3.11 icmp_seq=3 ttl=61 time=14.565 ms
84 bytes from 10.4.3.11 icmp_seq=4 ttl=61 time=15.085 ms
84 bytes from 10.4.3.11 icmp_seq=5 ttl=61 time=15.042 ms
```

Результат: все 5 ICMP-запросов получили ответы. Подтверждена IP-связность между VLAN 105 и VLAN 103.

## 6. Итоги работы

В ходе выполнения лабораторной работы:

1. Настроен OSPF на двух Spine и трёх Leaf-коммутаторах.
2. Все маршрутизаторы включены в Area 0.
3. Для каждого маршрутизатора настроен уникальный Router ID.
4. На физических соединениях Spine-Leaf задан тип сети point-to-point.
5. В OSPF включены Loopback-интерфейсы и клиентские SVI.
6. На Spine1 и Spine2 проверены OSPF-соседства: на каждом установлено по три соседства в состоянии FULL.
7. Проверено распространение маршрутов OSPF, включая клиентские подсети и Loopback-интерфейсы.
8. Подтверждена работа ECMP между Spine-коммутаторами.
9. Выполнены успешные ICMP-проверки IP-связности между клиентскими подсетями и сетевыми устройствами.

**Вывод:** OSPF Underlay настроен и обеспечивает IP-связность между сетевыми устройствами лабораторного стенда. Маршруты успешно распространяются между Spine и Leaf, а наличие равнозначных маршрутов подтверждает использование ECMP.
