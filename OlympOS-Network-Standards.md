# OlympOS Network Standards

## OlympOS nutzt das rednet von CCtweaked zur Kommunikation zwischen PCs

Damit eine kommunikation möglich ist nutzt das Netzwerk unterschiedliche Protokolle:

### Universale Protokolle:
| Protocol | Meaning |
| ------ | ---------------- |
| PING | Ping |
| REBOOT | Reboot PC |

Diese Protokolle können auf allen PCs genutzt werden um die gewünschte aktion auszuführen.

### Turtle Protokolle:
| Protocol | Meaning |
| ------ | ---------------- |
| T_LOGIN | New Turtle Login |
| T_EMERGENCY | Problem |
| T_ | Question |
| T_UPDATE | Update Turtle information|
| T_REQUEST | Turtle Request new Objective |

Diese Protokolle werden nur für die Kommunikation zwischen der TURTLE und dem DEMETER PC genutzt

### HERMES Protokolle:

| Protocol | Meaning |
| ------ | ---------------- |
| N/A | N/A |

Diese Protokolle werden nur für die Kommunikation zwischen der PCs im Hermes Netz genutzt.