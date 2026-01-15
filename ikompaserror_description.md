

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Информация об ошибках ](ap1713366.md) > [Интерфейс IKompasError ](ikompaserror.md) > [IKompasError- свойства ](ikompaserror_props.md) Description - Описание ошибки | Scroll [ [ [ ](ikompaserror_error3d.md "К следующему разделу")](ikompaserror_props.md "На уровень выше")](ikompaserror_code.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompaserror.md)

Тип данных:BSTR (строка).

Синтаксис Automation:

| Description = iObject.Description | Получить свойство ([* ](1.md)) |
| --- | --- |
| Description = iObject.GetDescription() | Получить свойство([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Description (&Description) | Получить свойство |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения. Позволяет получить символьное описание возникшей ошибки в системе КОМПАС. После выдачи описания ошибки она сбрасывается, т.е. устанавливается в etSuccess (Успешное завершение).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |