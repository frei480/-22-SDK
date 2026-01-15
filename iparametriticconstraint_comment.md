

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Ограничения ](bb2391397.md) > [Интерфейс IParametriticConstraint ](iparametriticconstraint.md) > [IParametriticConstraint - свойства ](iparametriticconstraint_props.md) Comment - Комментарий | Scroll [ [ [ ](iparametriticconstraint_constrainttype.md "К следующему разделу")](iparametriticconstraint_props.md "На уровень выше")](iparametriticconstraint_bisectorvariant.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iparametriticconstraint.md)

Тип данных: BSTR (строка)

Синтаксис Automation:

| Comment = iObject.Comment | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.Comment = Comment | Установить свойство ([* ](1.md)) |
| Comment = iObject.GetComment() | Получить свойство ([**](2.md)) |
| iObject.SetComment(Comment) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Comment = iObject->get_Comment() | Получить свойство |
| --- | --- |
| iObject->put_Comment(Comment) | Установить свойство |
  
Примечание:

1\. Свойство позволяет установить и получить комментарий. Используется только для ограничения "Размер с переменной" (ksCDimWithVariable). Комментарий можно установить для размеров при редактировании эскизов.

2\. Изменение параметра возможно на этапе создания ограничения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |