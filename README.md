# Лабораторные по безопасности сетей

Подборка практических работ в Cisco Packet Tracer: начальная настройка сетевого оборудования, VLAN, магистральные соединения, маршрутизация между VLAN и фильтрация трафика списками доступа.

Простейшая работа с двумя ПК и концентратором уже опубликована отдельно в [packet-tracer-basic-lan-lab](https://github.com/kitaraw/packet-tracer-basic-lan-lab), поэтому здесь она не дублируется.

## Содержание

| Лабораторная | Что отрабатывается |
| --- | --- |
| [01 — базовая LAN](https://github.com/kitaraw/packet-tracer-basic-lan-lab) | Два ПК, общая подсеть, ping и ARP; вынесена в отдельный репозиторий |
| [02 — начальная настройка Cisco](labs/02-initial-cisco-config/README.md) | Catalyst 2960, Cisco 1841, интерфейсы, адресация и проверка ping |
| [03 — VLAN и trunk](labs/03-vlan-and-trunk/README.md) | VLAN 20/30, access-порты, магистраль между двумя коммутаторами |
| [04 — inter-VLAN routing и ACL](labs/04-inter-vlan-acl/README.md) | Router-on-a-Stick, подинтерфейсы 802.1Q и фильтрация межсетевого трафика |

В каждом разделе задание сформулировано заново, а изображения разложены по этапам выполнения. Повторяющиеся титульные страницы, исходные отчёты и методические материалы в репозиторий не включены.

## English

A curated set of Cisco Packet Tracer security-networking exercises covering device initialization, VLAN segmentation, trunking, inter-VLAN routing, and extended ACL filtering. The basic two-host LAN is kept in a separate repository to avoid duplication.
