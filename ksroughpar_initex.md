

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Обозначение шероховатости ](ch1721808.md) > [Обозначение шероховатости (Интерфейс ksRoughPar) ](ksroughpar.md) > [ksRoughPar - методы ](ksroughpar_methods.md) InitEx - Инициализировать параметры | Scroll [ [ [ ](ksroughpar_setptext.md "К следующему разделу")](ksroughpar_methods.md "На уровень выше")](ksroughpar_init.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksroughpar.md)

Синтаксис Automation:

BOOL InitEx (int style);

Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Примечания:

1\. Метод обнуляет все параметры.

2\. Если [style](ksroughpar_style.md) = INDICATIN_TEXT_LINE_ARR, то создается динамический массив pText типа TEXT_LINE_ARR, в противном случае создается динамический массив pText типа CHAR_STR_ARR.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |