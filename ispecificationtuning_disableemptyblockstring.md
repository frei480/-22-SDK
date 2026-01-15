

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationTuning ](ispecificationtuning.md) > [ISpecificationTuning - свойства ](ispecificationtuning_props.md) DisableEmptyBlockString - Режим вывода пустых строк вокруг начала блока | Scroll [ [ [ ](ispecificationtuning_disableadditionalblockemptystrings.md "К следующему разделу")](ispecificationtuning_props.md "На уровень выше")](ispecificationtuning_disableemptystring.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationtuning.md)

Тип данных: BOOL

Синтаксис Automation:

| DisableEmptyBlockString = iObject.DisableEmptyBlockString | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.DisableEmptyBlockString = DisableEmptyBlockString | Установить свойство ([* ](1.md)) |
| DisableEmptyBlockString = iObject.GetDisableEmptyBlockString() | Получить свойство ([**](2.md)) |
| iObject.SetDisableEmptyBlockString (DisableEmptyBlockString) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DisableEmptyBlockString (&DisableEmptyBlockString) | Получить свойство |
| --- | --- |
| iObject->put_DisableEmptyBlockString (DisableEmptyBlockString) | Установить свойство |
  
Значения свойства:

| TRUE | \- не показывать пустые строки, обрамляющие название начала блоков спецификации, |
| --- | --- |
| FALSE | \- показывать пустые строки, обрамляющие название начала блоков спецификации. |
  
Примечание:

Позволяет включать и отключать показ пустых строк, обрамляющих название начала блоков спецификации.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |