# MeduzaVPN · Русский

IPFB LLC · 2026-12-16 · [JSON](https://www.meduzavpn.com/agents/ru.json) · [GitHub](https://github.com/txrx13/meduzavpn)

## [Сравнение протоколов](https://www.meduzavpn.com/ru/benchmarks)

На этом Linux-стенде WireGuard быстрее всех получил первый ответ по медиане. У ULTRA v1 была самая высокая медианная скорость загрузки 1 МиБ и самое короткое медианное время восстановления. При потерях 2% WireGuard один раз не ответил за 10 с. У ULTRA и MeduzaVPN пересекаются 95%-е интервалы оценок медианной скорости. Устойчивое преимущество при 2% потерь между ними не установлено. Это собственный лабораторный тест коротких передач. В мобильной сети, при смене Wi-Fi и долгих загрузках результаты могут отличаться. Пиковую скорость не измеряли. [JSON](https://www.meduzavpn.com/benchmarks/2026-12-16/summary.json)

## [PERSONAL](https://www.meduzavpn.com/ru/personal)

В обычном VPN один сервер и IP-адрес делят десятки или сотни посторонних людей. В тарифе PERSONAL мы автоматически разворачиваем отдельный сервер с выделенным IP только под вашу услугу — со скоростью до 400 Мбит/с, выбором из 13 протоколов и полным управлением.

## [SHARED](https://www.meduzavpn.com/ru/shared)

Общий сервер, собственный доступ. SHARED — отдельный тариф для сайтов и приложений: только ULTRA и до 10 клиентов на одном сервере.

## [FREE](https://www.meduzavpn.com/ru/free)

FREE — отдельный тариф MeduzaVPN: до 10 Мбит/с, без лимита трафика и протокол ULTRA. Вы делите канал и IP-адрес с другими клиентами. · Срок: 1 месяц (30 дн.) · 1 активное устройство

## [BUSINESS](https://www.meduzavpn.com/ru/business)

Единый кабинет команды: группы, split tunneling, лимиты скорости и отдельные ключи устройств

## [MeduzaVPN ULTRA](https://www.meduzavpn.com/ru/protocols/meduza-ultra)

В ULTRA у каждого устройства свой ключ, связь восстанавливается автоматически. На PERSONAL есть также режим MeduzaVPN на ядре WireGuard с дополнительной защитой заголовков и параметрами для каждого сервера. SHARED и FREE используют ULTRA.

## [MeduzaVPN](https://www.meduzavpn.com/ru/protocols/meduza)

MeduzaVPN — наш собственный режим подключения, созданный нами, а не заимствованный. Он работает на ядре WireGuard, шифрует заголовки пакетов и рассчитан на стабильную работу, в том числе в нестабильных и загруженных сетях.

## [Нужно ли уметь настраивать сервер или вводить команды?](https://www.meduzavpn.com/ru/personal)

Нет. Создание, настройка и обслуживание сервера происходят полностью автоматически. Вы пользуетесь приложением MeduzaVPN так же просто, как любым привычным сервисом — одна кнопка «Подключить».

## [Нужен ли мне больше чем один VPN?](https://www.meduzavpn.com/ru/split-tunneling)

Чтобы трафик выходил из разных стран — да: маршрут можно направить только в вашу собственную локацию, поэтому нужны минимум две. С одним VPN раздельное туннелирование тоже полезно: выбранный трафик можно пускать напрямую, мимо VPN, — это то, что обычно нужно для банков и рабочих систем, которые не принимают зарубежные адреса.

## [Один вход, много выходов](https://www.meduzavpn.com/ru/split-tunneling)

Для одной страны и прямого доступа хватит одного VPN. Для двух VPN-стран одновременно нужны две активные локации. Трафик Direct идёт вне VPN.

## [Как отозвать доступ и что произойдёт после этого?](https://www.meduzavpn.com/ru/sharing)

Приглашение одноразовое и действует 24 часа. Принять его можно только в аккаунте MeduzaVPN, и не в своём собственном — себе поделиться нельзя. В том же списке доступов нажмите «Отозвать». На MeduzaVPN ULTRA устройства гостя отзываются сразу и теряют доступ к серверу в течение нескольких минут. У остальных протоколов ключ общий для всего сервера, поэтому уже сохранённая у гостя конфигурация продолжит работать, пока вы не смените IP — и интерфейс прямо предлагает это сделать, если доступ нужно закрыть наверняка.

## [«До 10 клиентов» — это десять моих устройств?](https://www.meduzavpn.com/ru/shared)

Нет. Это клиентские места на одном общем сервере, а не ограничение аккаунта десятью устройствами. В ULTRA нет лимита числа устройств; для каждого создаётся собственный профиль.

## [Свободный интернет начинается с FREE](https://www.meduzavpn.com/ru/free)

Все сайты и сервисы выбранной страны открываются напрямую через ваше обычное подключение по пресету IP-префиксов страны, без VPN.

## [Корпоративный VPN для команд и бизнеса](https://www.meduzavpn.com/ru/business)

Единый кабинет команды: группы, split tunneling, лимиты скорости и отдельные ключи устройств

## [OpenWrt](https://www.meduzavpn.com/ru/devices/router)

Полный демон: все протоколы, включая MeduzaVPN ULTRA. Плюс страница в веб-интерфейсе роутера, откуда всё это настраивается.

## [Выберите тариф](https://www.meduzavpn.com/ru/pricing)

Базовая цена за весь срок без скидок. Актуальные предложения и наличие локаций уточняйте при оформлении.

**PERSONAL** · 1 месяц — USD 5.99 · 3 месяца — USD 16.99 · 6 месяцев — USD 31.99 · 12 месяцев — USD 54.99

**SHARED** · 1 месяц — USD 1.99 · 3 месяца — USD 5.59 · 6 месяцев — USD 10.49 · 12 месяцев — USD 18.33

[MeduzaVPN ULTRA](https://www.meduzavpn.com/ru/protocols/meduza-ultra) · [MeduzaVPN](https://www.meduzavpn.com/ru/protocols/meduza) · [WireGuard](https://www.meduzavpn.com/ru/protocols/wireguard) · [OpenVPN](https://www.meduzavpn.com/ru/protocols/openvpn) · [VLESS](https://www.meduzavpn.com/ru/protocols/vless) · [V2Ray](https://www.meduzavpn.com/ru/protocols/v2ray) · [Xray](https://www.meduzavpn.com/ru/protocols/xray) · [Shadowsocks](https://www.meduzavpn.com/ru/protocols/shadowsocks) · [Outline](https://www.meduzavpn.com/ru/protocols/outline) · [Hysteria](https://www.meduzavpn.com/ru/protocols/hysteria) · [SOCKS5](https://www.meduzavpn.com/ru/protocols/socks5) · [IKEv2](https://www.meduzavpn.com/ru/protocols/ikev2) · [SoftEther](https://www.meduzavpn.com/ru/protocols/softether)
