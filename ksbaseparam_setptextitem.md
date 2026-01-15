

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Обозначение базы (Интерфейс ksBaseParam) ](ksbaseparam.md) > [ksBaseParam - методы ](ksbaseparam_methods.md) SetPTextItem - Установить указатель на интерфейс динамического массива компонент текcта ksDynamicArray типа TEXT_ITEM_ARR | Scroll [ [ [ ](ch1721808.md "К следующему разделу")](ksbaseparam_methods.md "На уровень выше")](ksbaseparam_init.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksbaseparam.md)

Синтаксис Automation:

BOOL SetPTextItem (LPDISPATCH pTextItem);

Входной параметр:

| pTextItem | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md) типа TEXT_ITEM_ARR. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Массив используется при [ksBaseParam::type](ksbaseparam_type.md) = TRUE.

Смотрите также: [TextItemParam](structtextitemparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |