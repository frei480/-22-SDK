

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [Интерфейс IDocumentFrame ](idocumentframe.md) > [IDocumentFrame - методы ](idocumentframe_methods.md) SetGabaritModifying - Сообщить окну документа, что библиотека меняет габарит документа | Scroll [ [ [ ](idocumentframe_setzoomscale.md "К следующему разделу")](idocumentframe_methods.md "На уровень выше")](idocumentframe_refreshwindow.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocumentframe.md)

Синтаксис Automation:

void SetGabaritModifying();

Синтаксис COM:

SetGabaritModifying();

Примечание:

Использование метода может понадобиться для собственного рисования в окне. Если габарит изменен, то это приведет к генерации события frAddGabarit (определение габаритов документа) из [ksDocumentFrameNotify](ksdocumentframenotify.md). В обработчике события frAddGabarit библиотека может указать свой габаритный прямоугольник, если документ является чертежом или фрагментом или свой габаритный куб, если документ является моделью. Значение габарита библиотеки сложится с габаритом документа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |