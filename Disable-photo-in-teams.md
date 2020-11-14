# Блокировка замены фотографий в Teams
## Подключаемся к Exchange Online (Microsoft 365)
> Connect-ExchangeOnline -UserPrincipalName xxxx@xxxxxx.onmicrosoft.com -ShowProgress $true
## Первый способ - отдельные пользователи
Создаем новую политику (в ней параметры копируются из основной политики)

> New-OWAMailboxPolicy -Name OWAMailboxPolicy-xxxxx

Запрещаем менять фотографии в этой политике

> Set-OWAMailboxPolicy -Identity "OWAMailboxPolicy-xxxxx" -SetPhotoEnabled $False

Назначаем политику на пользователей

> Set-CASMailbox -Identity xxxxx -OWAMailboxPolicy OWAMailboxPolicy-xxxxx

## Второй способ - назначаем сразу на всех текущую политику
> Get-OWAMailboxPolicy | Set-OWAMailboxPolicy -SetPhotoEnabled $False

> Get-CASMailbox -ResultSize Unlimited | Set-CASMailbox -OWAMailboxPolicy Default

## Отключаемся от Exchange
> Disconnect-ExchangeOnline