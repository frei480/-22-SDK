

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Ограничения ](bb2391397.md) > [Интерфейс IDrawingObject1 ](idrawingobject1.md) > [IDrawingObject1 - методы ](idrawingobject1_methods.md) NewConstraint - Создать новое ограничение | Scroll [ [ [ ](bb2370796.md "К следующему разделу")](idrawingobject1_methods.md "На уровень выше")](idrawingobject1_gethyperlinkparam.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawingobject1.md)

Синтаксис Automation:

LPDISPATCH NewConstraint();

Синтаксис COM:

HRESULT NewConstraint([out, retval] IParametriticConstraint** Result);

Возвращаемое значение:

указатель на интерфейс [IParametriticConstraint](iparametriticconstraint.md) параметрического ограничения

Примечание:

Метод создает новое параметрическое ограничение. Для изменения параметров ограничения, необходимо задать его свойства. Ограничение появится в модели и вступит в силу после вызова метода [IParametriticConstraint::Create](iparametriticconstraint_create.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |