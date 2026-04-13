# Лабораторная работа: Базовая настройка коммутатора Cisco

## Цель работы
Проверить конфигурацию коммутатора по умолчанию, выполнить базовую настройку коммутатора Cisco, назначить IP-адрес интерфейсу VLAN 1, настроить консольный и удалённый доступ, а также проверить сетевую связность между коммутатором и ПК.

## Топология
В работе использовались:
- коммутатор **S1**
- персональный компьютер **PC-A**

Подключения:
- **консольный кабель**: PC → Console порт коммутатора
- **Ethernet-кабель**: PC → **FastEthernet0/6** коммутатора S1

![Топология](images/topology.png)

---

## Таблица адресации

| Устройство | Интерфейс | IP-адрес | Маска |
|---|---|---|---|
| S1 | VLAN 1 | `192.168.1.2` | `255.255.255.0` |
| PC-A | NIC | `192.168.1.10` | `255.255.255.0` |

---

## Используемое оборудование и ПО
- Коммутатор Cisco Catalyst 2960
- ПК
- Консольный кабель
- Ethernet-кабель
- Эмулятор терминала / Packet Tracer

---

# Ход работы

## Часть 1. Проверка конфигурации коммутатора по умолчанию

### 1. Подключение к коммутатору
Первоначальная настройка выполнялась через консольное подключение. Удалённый доступ по Telnet или SSH на этом этапе использовать нельзя, так как у коммутатора по умолчанию отсутствует IP-адрес управления и не настроены линии VTY.

---

### 2. Переход в привилегированный режим EXEC

```bash
enable
```

---

### 3. Проверка текущей конфигурации по умолчанию

На первом этапе была проверена исходная конфигурация коммутатора до внесения изменений.

```bash
show running-config
```

Результат показал, что коммутатор находился в состоянии, близком к конфигурации по умолчанию:
- имя устройства: `Switch`;
- шифрование паролей отключено: `no service password-encryption`;
- интерфейсу `Vlan1` IP-адрес не назначен;
- интерфейс `Vlan1` находится в состоянии `shutdown`;
- пароль консоли не настроен;
- баннер MOTD отсутствует;
- секретный пароль `enable secret` отсутствует.

Фрагмент исходной конфигурации:

```bash
show running-config
Building configuration...

Current configuration : 1080 bytes
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname Switch
!
!
!
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
!
interface FastEthernet0/2
!
interface FastEthernet0/3
!
interface FastEthernet0/4
!
interface FastEthernet0/5
!
interface FastEthernet0/6
 shutdown
!
interface FastEthernet0/7
!
interface FastEthernet0/8
!
interface FastEthernet0/9
!
interface FastEthernet0/10
!
interface FastEthernet0/11
!
interface FastEthernet0/12
!
interface FastEthernet0/13
!
interface FastEthernet0/14
!
interface FastEthernet0/15
!
interface FastEthernet0/16
!
interface FastEthernet0/17
!
interface FastEthernet0/18
!
interface FastEthernet0/19
!
interface FastEthernet0/20
!
interface FastEthernet0/21
!
interface FastEthernet0/22
!
interface FastEthernet0/23
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
!
interface GigabitEthernet0/2
!
interface Vlan1
 no ip address
 shutdown
!
!
!
!
line con 0
!
line vty 0 4
 login
line vty 5 15
 login
!
!
!
!
end
```

---

### 4. Проверка startup-конфигурации

```bash
show startup-config
```

Результат:

```text
startup-config is not present
```

Это означает, что стартовая конфигурация в NVRAM отсутствовала.

---

### 5. Проверка интерфейсов

```bash
show ip interface brief
show interface f0/6
```

На начальном этапе:
- все физические интерфейсы были без IP-адресов;
- `Vlan1` был без IP-адреса и находился в состоянии `administratively down`;
- порт `FastEthernet0/6` использовался для подключения ПК согласно заданию.

---

### 6. Проверка версии IOS и flash-памяти

```bash
show version
show flash
```

В ходе проверки определяются:
- версия Cisco IOS;
- имя файла образа системы;
- содержимое flash-памяти.

- **Версия Cisco IOS:** `Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)`
- **Файл образа системы:** `c2960-lanbasek9-mz.150-2.SE4.bin`


---

## Ответы на вопросы по части 1

### Почему для первоначальной настройки необходимо использовать консольное подключение?
Потому что в начальном состоянии у коммутатора ещё нет IP-адреса управления, не настроены линии VTY и недоступен удалённый вход по Telnet или SSH. Поэтому первичная настройка выполняется только через консоль.

### Сколько интерфейсов FastEthernet имеется на коммутаторе Cisco 2960?
**24 интерфейса FastEthernet**.

### Сколько интерфейсов GigabitEthernet имеется на коммутаторе Cisco 2960?
**2 интерфейса GigabitEthernet**.

### Каков диапазон значений VTY-линий?
Диапазон линий VTY: **0–15**.

### Почему появляется сообщение `startup-config is not present`?
Потому что стартовая конфигурация ещё не была сохранена в NVRAM.

### Назначен ли IP-адрес интерфейсу VLAN 1 по умолчанию?
Нет, по умолчанию IP-адрес интерфейсу VLAN 1 не назначен.

### Находится ли интерфейс VLAN 1 во включённом состоянии по умолчанию?
По умолчанию интерфейс `Vlan1` находился в состоянии `administratively down`, то есть административно выключен.

### Какие выходные данные видны при проверке `show ip interface brief` до настройки?
До настройки интерфейс `Vlan1` отображался как:
- `unassigned`
- `administratively down`
- `down`

### Интерфейс `FastEthernet0/6` включён или выключен?
По умолчанию интерфейс включен, но предварительно был выключен при использовании `Netlab`.

### Что нужно сделать, чтобы включить интерфейс?
Нужно перейти в режим настройки интерфейса и выполнить команду:

```bash
configure terminal
interface fastethernet0/6
no shutdown
```

---

## Часть 2. Настройка основных параметров коммутатора

### 1. Базовая настройка устройства

Были выполнены следующие команды:

```bash
configure terminal
no ip domain-lookup
hostname S1
service password-encryption
enable secret class
banner motd #Unauthorized access is strictly prohibited!#
```

---

### 2. Назначение IP-адреса интерфейсу VLAN 1

```bash
interface vlan 1
ip address 192.168.1.2 255.255.255.0
no shutdown
exit
```

---

### 3. Настройка консольного доступа

```bash
line con 0
password cisco
logging synchronous
login
exit
```

---

### 4. Настройка удалённого доступа по VTY

Для удалённого доступа настроены линии `vty 0 4`:

```bash
line vty 0 4
password cisco
logging synchronous
login
exit
```

Дополнительно, **в целях безопасности**, для линий `vty 5 15` пароль не задавался, а команда `login` была оставлена. Это фактически запрещает удалённый вход через данные линии, сохранив возможность управления только через диапазон `vty 0 4`.

```bash
line vty 5 15
login
```

Такое решение уменьшает поверхность доступа и ограничивает число удалённых сессий.

---

### 5. Для чего нужна команда `login`?
Команда `login` включает проверку пароля на линии доступа и заставляет устройство требовать аутентификацию при подключении.

---

## Часть 3. Настройка ПК и проверка связности

### 1. Настройка IP-адреса на PC-A
На компьютере PC-A были заданы:
- IP-адрес: `192.168.1.10`
- Маска подсети: `255.255.255.0`

---

### 2. Проверка сетевой связности

Проверка связи между коммутатором и ПК была выполнена командой:

```bash
ping 192.168.1.10
```

Результат:

```text
S1#ping 192.168.1.10

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.1.10, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/1/4 ms
```

Это подтверждает корректную настройку IP-адресации и наличие сетевого соединения между S1 и PC-A.

C ПК можно также добавить проверку:

```bash
C:\>ping 192.168.1.2

Pinging 192.168.1.2 with 32 bytes of data:

Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

```

---

### 3. Проверка удалённого доступа по Telnet
Для удалённого подключения используется адрес управления коммутатора:

```text
C:\>telnet 192.168.1.2
Trying 192.168.1.2 ...Open Unauthorized access is strictly prohibited!
```

Для входа на настроенные линии VTY:
- пароль линии: `cisco`

Для перехода в привилегированный режим:
- команда: `enable`
- секретный пароль: `class`


---

## Итоговая конфигурация коммутатора

После выполнения базовой настройки коммутатор получил:
- имя `S1`;
- `enable secret`;
- шифрование паролей;
- IP-адрес на `Vlan1`;
- баннер MOTD;
- пароль на консоль;
- пароль на `vty 0 4`;
- ограничение доступа через `vty 5 15`.

Ниже приведён фрагмент итоговой конфигурации:

```bash
version 15.0
service password-encryption
hostname S1
enable secret 5 <hidden>
no ip domain-lookup

interface Vlan1
 ip address 192.168.1.2 255.255.255.0

banner motd ^C Unauthorized access is strictly prohibited! ^C

line con 0
 password 7 <hidden>
 logging synchronous
 login

line vty 0 4
 password 7 <hidden>
 logging synchronous
 login

line vty 5 15
 login
```

---

## Ответы на вопросы для повторения

### Зачем необходимо настраивать пароль VTY для коммутатора?
Пароль VTY необходим для ограничения удалённого доступа к коммутатору и предотвращения несанкционированного подключения.

### Что нужно сделать, чтобы пароли не отправлялись в незашифрованном виде?
Нужно использовать **SSH вместо Telnet**, поскольку Telnet передаёт логины, пароли и команды в открытом виде.

---

## Использованные команды

```bash
enable
show running-config
show startup-config
show ip interface brief
show interface f0/6
show version
show flash

configure terminal
no ip domain-lookup
hostname S1
service password-encryption
enable secret class
banner motd #Unauthorized access is strictly prohibited!#

interface vlan 1
ip address 192.168.1.2 255.255.255.0
no shutdown
exit

line con 0
password cisco
logging synchronous
login
exit

line vty 0 4
password cisco
logging synchronous
login
exit

line vty 5 15
login
exit
```

---

## Вывод
В ходе лабораторной работы была проверена конфигурация коммутатора Cisco по умолчанию, выполнена базовая настройка устройства, назначен IP-адрес интерфейсу `Vlan1`, настроены консольный и удалённый доступ, а также проверена связность между коммутатором и ПК. Дополнительно в целях повышения безопасности доступ через линии `vty 5 15` был ограничен, а удалённое управление оставлено только через `vty 0 4`.
