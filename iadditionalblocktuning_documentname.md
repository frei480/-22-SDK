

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс IAdditionalBlockTuning ](iadditionalblocktuning.md) > [IAdditionalBlockTuning - свойства ](iadditionalblocktuning_props.md) DocumentName - Имя файла документа, по которому устанавливается имя блока дополнительных (вложенных) разделов | Scroll [ [ [ ](iadditionalblocktuning_firstonsheet.md "К следующему разделу")](iadditionalblocktuning_props.md "На уровень выше")](iadditionalblocktuning_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iadditionalblocktuning.md)

Тип данных: BSTR (строка)

Синтаксис Automation:

| DocumentName = iObject.DocumentName | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.DocumentName = DocumentName | Установить свойство ([* ](1.md)) |
| DocumentName = iObject.GetDocumentName() | Получить свойство ([**](2.md)) |
| iObject.SetDocumentName (DocumentName) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DocumentName (&DocumentName) | Получить свойство |
| --- | --- |
| iObject->put_DocumentName (DocumentName) | Установить свойство |
  
Примечание:

Позволяет получить\изменить полное имя файла КОМПАС-документа для связи с заголовком блока. Обозначение из этого файла может включаться в заголовок блока. Чтобы это включение было возможно, имя блока (заданное при настройке стиля спецификации) должно содержать синтаксическую конструкцию вида #XXX# (Количество и тип символов между «решетками» не имеет значения). Вместо этой конструкции в заголовок блока в спецификации будет подставлено обозначение, полученное из документа, путь к которому указан в этом свойстве. Таким образом, указание документа имеет смысл лишь при настройке блоков, заголовки которых содержат конструкцию вида #XXX#. Обычно для связи с заголовком блока выбирается электромонтажный чертеж или таблица соединений.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |