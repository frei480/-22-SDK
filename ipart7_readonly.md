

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IPart7 ](ipart7.md) > [IPart7 - свойства ](ipart7_props.md) ReadOnly - Тип доступа к компоненту | Scroll [ [ [ ](ipart7_revealcomposition.md "К следующему разделу")](ipart7_props.md "На уровень выше")](ipart7_placement.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipart7.md)

Тип данных: из перечисления [ksPartAccessTypeEnum](kspartaccesstypeenum.md)

Синтаксис Automation:

| ReadOnly = Object.ReadOnly | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ReadOnly = ReadOnly | Установить свойство ([* ](1.md)) |
| ReadOnly = Object.GetReadOnly() | Получить свойство ([**](2.md)) |
| Object.SetReadOnly( ReadOnly ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ReadOnly( &ReadOnly ) | Получить свойство |
| --- | --- |
| Object.put_ReadOnly( ReadOnly ) | Установить свойство |
  
Свойство позволяет устанавливать и получать тип доступа к компоненту.

Примечание:

Тип ksATDisable установить нельзя. Он возвращается в том случае, если смена доступа защищена паролем.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |