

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Интерфейс IApplication ](iapplication.md) > [IApplication - методы ](iapplication_methods.md) IsKompasCommandCheck - Проверить, нажата ли кнопка команды | Scroll [ [ [ ](iapplication_messageboxex.md "К следующему разделу")](iapplication_methods.md "На уровень выше")](iapplication_iskompascommandenable.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iapplication.md)

Синтаксис Automation:

long IsKompasCommandCheck (long commandID);

Синтаксис COM:

HRESULT IsKompasCommandCheck (long commandID, long * retVal);

Входные параметры:

| commandID | \- константа из перечисления [ProcessTypeEnum](processtypeenum.md) или [ksKompasCommandEnum](kskompascommandenum.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- кнопка нажата, |
| --- | --- |
| 0 | \- кнопка отжата. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |