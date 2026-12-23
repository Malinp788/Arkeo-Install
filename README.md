<p>
  <a href="https://github.com/Malinp788"><img src="assets/header.svg" alt="Arkeo Mainnet, установка ноды и валидатора" width="100%"></a>
</p>

# Установка ноды и валидатора Arkeo Mainnet

Пошаговый гайд: от чистого сервера до работающего валидатора.

## Требования

| Ресурс | Минимум |
|:--|:--|
| Процессор | 4 ядра |
| Память | 8 GB RAM |
| Диск | 100 GB SSD или NVMe, со временем понадобится больше |
| Сеть | 10 МБ/с на загрузку и отдачу |
| Система | Ubuntu 20.04 или 22.04, права root |

## Содержание

1. [Системные пакеты](#1-системные-пакеты)
2. [Установка Go](#2-установка-go)
3. [Сборка Arkeo](#3-сборка-arkeo)
4. [Сервис systemd](#4-сервис-systemd)
5. [Настройка клиента](#5-настройка-клиента)
6. [Инициализация ноды](#6-инициализация-ноды)
7. [Genesis и addrbook](#7-genesis-и-addrbook)
8. [Сиды и пиры](#8-сиды-и-пиры)
9. [Минимальная цена газа](#9-минимальная-цена-газа)
10. [Pruning](#10-pruning)
11. [Свои порты (опционально)](#11-свои-порты-опционально)
12. [Быстрая синхронизация через snapshot](#12-быстрая-синхронизация-через-snapshot)
13. [Запуск ноды](#13-запуск-ноды)
14. [Проверка синхронизации](#14-проверка-синхронизации)
15. [Кошелёк](#15-кошелёк)
16. [Валидатор](#16-валидатор)

---

## 1. Системные пакеты

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install curl git jq lz4 build-essential -y
```

## 2. Установка Go

```bash
# Удаление старой версии Go (если была)
sudo rm -rf /usr/local/go
# Скачивание и установка Go 1.23.0
curl -Ls https://go.dev/dl/go1.23.0.linux-amd64.tar.gz | sudo tar -xzf - -C /usr/local
# Создание файла с переменной окружения для системного уровня
echo 'export PATH=$PATH:/usr/local/go/bin' | sudo tee /etc/profile.d/golang.sh
# Добавление переменной окружения в пользовательский профиль
echo 'export PATH=$PATH:/usr/local/go/bin' >> $HOME/.profile
echo 'export PATH=$PATH:$HOME/go/bin' >> $HOME/.profile
# Применение изменения текущей сессии
export PATH=$PATH:/usr/local/go/bin
export PATH=$PATH:$HOME/go/bin
# Проверка версии Go
go version
```

## 3. Сборка Arkeo

Перед сборкой проверь [актуальную версию](https://github.com/arkeonetwork/arkeo/tags). На декабрь 2026 сеть работает на v1.0.17.
```bash
cd ~
git clone https://github.com/arkeonetwork/arkeo
cd arkeo
git checkout v1.0.17
make install
arkeod version
```

## 4. Сервис systemd

```bash
tee /etc/systemd/system/arkeod.service > /dev/null << EOF
[Unit]
Description=Arkeo Mainnet node service
After=network.target

[Service]
Type=simple
User=$USER
ExecStart=$(which arkeod) start --home $HOME/.arkeo
Restart=on-failure
RestartSec=10
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
EOF
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable arkeod
```

## 5. Настройка клиента

```bash
arkeod config set client chain-id arkeo-main-v1
arkeod config set client keyring-backend file
arkeod config set client node tcp://localhost:26657
```

## 6. Инициализация ноды

```bash
MONIKER="ТВОЙ_МОНИКЕР"
arkeod init "$MONIKER" --chain-id arkeo-main-v1
```

## 7. Genesis и addrbook

```bash
curl -Ls -o $HOME/.arkeo/config/addrbook.json https://snapshots.polkachu.com/addrbook/arkeo/addrbook.json
curl -Ls -o $HOME/.arkeo/config/genesis.json https://snapshots.polkachu.com/genesis/arkeo/genesis.json
```

## 8. Сиды и пиры

```bash
seeds="4d2c67a1d732679826b2f71c833e94b3718c2b50@seed2.arkeo.network:26656,416bd4379fa4fa3e76e59e4415396f727463142e@seed.arkeo.network:26656"
sed -i -e "s|^seeds *=.*|seeds = \"$seeds\"|" $HOME/.arkeo/config/config.toml
peers="e21ebcb0b2694e7b316f2f8de883300cffc93b32@peer1.arkeo.network:26656,b8653eecacbe3f413046beb0e8b53d8f520c925e@peer2.arkeo.network:26656,f3037b238720c022be888890b7d8ecb516ae2a05@peer3.arkeo.network:26656,2e0a5e51ae1eabf527eb54632feb6a90ae0704ba@204.16.245.181:26656,4b60b22753c88f3cd6ba42dae8170e1a22429e76@141.95.3.94:26656,56a47e4ad462edfba90d0409785bc56196fdf376@51.89.98.102:55926,57c53dc1149c8696c839fc5a230579327d650e4c@65.109.114.178:26656,637609e9fe4618fe1d5c7c3564dc9ce4678abf61@142.132.251.87:15856,beaf7267d852cfbaaaaccbc1f92e785e5e0f0420@18.218.164.255:26656,de8f228211e72e8bb206e4f0f5e6e703cb2505eb@95.217.36.103:26656,e077b7ffdfcd6ea6826a126d0003a98fe0218bf7@213.239.194.132:15856,e87f1d4cfa4b7c70defa93dffefc450e2a1c1dc4@44.240.61.167:26656,fc03a34ea37cee3d97391cee11bffc792560cd61@46.4.32.57:26656,a3998b8a50765975be2be59954db0f6de66f92e3@5.161.246.27:36657"
sed -i -e "s|^persistent_peers *=.*|persistent_peers = \"$peers\"|" $HOME/.arkeo/config/config.toml
```

## 9. Минимальная цена газа

```bash
sed -i -e "s|^minimum-gas-prices *=.*|minimum-gas-prices = \"0.001uarkeo\"|" $HOME/.arkeo/config/app.toml
```

## 10. Pruning

Уменьшает объём данных на диске.
```bash
sed -i \
  -e 's|^pruning *=.*|pruning = "custom"|' \
  -e 's|^pruning-keep-recent *=.*|pruning-keep-recent = "100"|' \
  -e 's|^pruning-keep-every *=.*|pruning-keep-every = "0"|' \
  -e 's|^pruning-interval *=.*|pruning-interval = "10"|' \
  $HOME/.arkeo/config/app.toml
```

## 11. Свои порты (опционально)

```bash
export CUSTOM_PORT=163  # твой префикс порта
# Обновление config.toml
sed -i -e "s%proxy_app = \".*\"%proxy_app = \"tcp://127.0.0.1:${CUSTOM_PORT}58\"%;
s%laddr = \"tcp://127.0.0.1:.*\"%laddr = \"tcp://127.0.0.1:${CUSTOM_PORT}57\"%;
s%pprof_laddr = \".*\"%pprof_laddr = \"localhost:${CUSTOM_PORT}60\"%;
s%laddr = \"tcp://0.0.0.0:.*\"%laddr = \"tcp://0.0.0.0:${CUSTOM_PORT}56\"%;
s%prometheus_listen_addr = \".*\"%prometheus_listen_addr = \":${CUSTOM_PORT}66\"%" $HOME/.arkeo/config/config.toml
# Обновление app.toml
sed -i -e "s%address = \"tcp://localhost:.*\"%address = \"tcp://localhost:${CUSTOM_PORT}17\"%;
s%address = \":.*80\"%address = \":${CUSTOM_PORT}80\"%;
s%address = \"localhost:.*90\"%address = \"localhost:${CUSTOM_PORT}90\"%;
s%address = \"localhost:.*91\"%address = \"localhost:${CUSTOM_PORT}91\"%;
s%address = \"0.0.0.0:.*45\"%address = \"0.0.0.0:${CUSTOM_PORT}45\"%;
s%ws-address = \"0.0.0.0:.*46\"%ws-address = \"0.0.0.0:${CUSTOM_PORT}46\"%" $HOME/.arkeo/config/app.toml
# Настройка CLI
arkeod config set client node tcp://localhost:${CUSTOM_PORT}57
```
Проверка портов:
```bash
grep -nE "proxy_app|laddr|pprof_laddr|prometheus_listen_addr" $HOME/.arkeo/config/config.toml
grep -nE "address|ws-address" $HOME/.arkeo/config/app.toml
```

## 12. Быстрая синхронизация через snapshot

Найди ссылку на свежий снапшот, например у [Polkachu](https://polkachu.com/tendermint_snapshots/arkeo), и подставь её вместо `<ССЫЛКА>`.

> ⚠️ Перед удалением `data` сохрани `priv_validator_state.json`. Без него работающий валидатор может подписать блок дважды.

```bash
sudo systemctl stop arkeod
cd $HOME/.arkeo
wget -O arkeo_snapshot.tar.lz4 "<ССЫЛКА>"
cp data/priv_validator_state.json priv_validator_state.json.backup
rm -rf data
lz4 -dc arkeo_snapshot.tar.lz4 | tar -xf - -C $HOME/.arkeo
cp priv_validator_state.json.backup data/priv_validator_state.json
rm arkeo_snapshot.tar.lz4
```

## 13. Запуск ноды

```bash
sudo systemctl start arkeod
sudo journalctl -u arkeod -f --no-hostname -o cat
```

## 14. Проверка синхронизации

```bash
arkeod status 2>&1 | jq .sync_info
```
Когда `catching_up` станет `false`, нода синхронизирована.

## 15. Кошелёк

| Действие | Команда |
|:--|:--|
| Создать кошелёк | `arkeod keys add wallet` |
| Восстановить из seed-фразы | `arkeod keys add wallet --recover` |
| Список кошельков | `arkeod keys list` |
| Адрес кошелька | `arkeod keys show wallet -a` |
| Адрес валидатора | `arkeod keys show wallet --bech val -a` |

> Сохрани seed-фразу в надёжном месте и никому её не показывай.

## 16. Валидатор

Регистрируй валидатора только после полной синхронизации ноды.

### Создание

Получи публичный ключ валидатора:
```bash
arkeod tendermint show-validator
```
Создай файл `validator.json` и вставь в поле `key` полученный ключ:
```bash
nano validator.json
```
```json
{
  "pubkey": {
    "@type": "/cosmos.crypto.ed25519.PubKey",
    "key": "ТВОЙ_ПАБЛИК_КЛЮЧ"
  },
  "amount": "1000000uarkeo",
  "moniker": "ТВОЙ_МОНИКЕР",
  "identity": "ТВОЙ_KEYBASE_ID",
  "website": "ТВОЙ_САЙТ",
  "security": "",
  "details": "КРАТКОЕ_ОПИСАНИЕ",
  "commission-rate": "0.05",
  "commission-max-rate": "0.20",
  "commission-max-change-rate": "0.01",
  "min-self-delegation": "1"
}
```
Зарегистрируй валидатора:
```bash
arkeod tx staking create-validator validator.json \
  --from wallet \
  --chain-id arkeo-main-v1 \
  --gas auto \
  --gas-adjustment 1.4 \
  --gas-prices 0.001uarkeo
```

### Делегирование

```bash
arkeod tx staking delegate <АДРЕС_ВАЛИДАТОРА> 1000000uarkeo \
  --from wallet \
  --chain-id arkeo-main-v1 \
  --gas auto \
  --gas-adjustment 1.4 \
  --gas-prices 0.001uarkeo \
  -y
```

### Отзыв делегирования

```bash
arkeod tx staking unbond <АДРЕС_ВАЛИДАТОРА> <СУММА>uarkeo \
  --from wallet \
  --chain-id arkeo-main-v1 \
  --gas auto \
  --gas-adjustment 1.4 \
  --gas-prices 0.001uarkeo \
  -y
```

---

Другие гайды и мои валидаторы: [профиль Monika](https://github.com/Malinp788)
