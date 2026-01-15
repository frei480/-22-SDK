

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Менеджер лицензий ](ap1981077.md) > [Интерфейс IApplicationLicenseManager ](iapplicationlicensemanager.md) > [IApplicationLicenseManager - методы ](iapplicationlicensemanager_methods.md) EnableKompasInvisible - Установить ключ для КОМПАС- Invisible | Scroll [ [ [ ](iapplicationlicensemanager_registerlibrarynumber.md "К следующему разделу")](iapplicationlicensemanager_methods.md "На уровень выше")](iapplicationlicensemanager_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iapplicationlicensemanager.md)

Синтаксис Automation:

BOOL EnableKompasInvisible( BSTR Key, BSTR Signature );

Синтаксис COM:

HRESULT EnableKompasInvisible( BSTR Key, BSTR Signature, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Входные параметры:

| Key | \- имя (передается из внешнего приложения), |
| --- | --- |
| Signature | \- лицензия для проверки подлинности (передается из внешнего приложения). |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |