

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Выносной элемент (Интерфейс ksRemoteElementParam) ](ksremoteelementparam.md) > [ksRemoteElementParam - методы ](ksremoteelementparam_methods.md) Init - Инициализировать параметры | Scroll [ [ [ ](ksremoteelementparam_getptext.md "К следующему разделу")](ksremoteelementparam_methods.md "На уровень выше")](ksremoteelementparam_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksremoteelementparam.md)

Синтаксис Automation:

BOOL Init (long style);

Входной параметр:

| (long) style | \- стиль текста. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечания:

1\. Метод обнуляет поля структуры параметров [RemoteElementParam](remoteelementparam.md), которую обслуживает.

2\. Если style == INDICATIN_TEXT_LINE_ARR, то создается динамический массив строк текста TEXT_LINE_ARR. Его структура описывается [TextLineParam](structtextlineparam.md).

3\. Если style == 0, то создается динамический массив указателей на строки символов CHAR_STR_ARR.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |