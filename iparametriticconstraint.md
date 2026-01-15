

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Ограничения ](bb2391397.md) Интерфейс IParametriticConstraint | Scroll [ [ [ ](iparametriticconstraint_props.md "К следующему разделу")](bb2391397.md "На уровень выше")](bb2391397.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметрического ограничения.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IParametriticConstraint](iparametriticconstraint.md)

Описание:

Интерфейс позволяет получить доступ к параметрическому ограничению в 2D документе.

Изменение параметров ограничения возможно на этапе создания ограничения. Создать ограничение можно при помощи метода [IDrawingObject1::NewConstraint](idrawingobject1_newconstraint.md).

Если необходимо отредактировать параметрическое ограничение, то его нужно удалить и создать новое с нужными параметрами.

Примечание:

1\. Аналоги интерфейса в API5:

API Экспортных функций:

•Структура параметров: [ConstraintParam](structconstraintparam.md).

Функции:

•[ksSetObjConstraint](kssetobjconstraint.md) \- Установить параметрическое ограничение.

•[ksDestroyObjConstraint](ksdestroyobjconstraint.md) \- Разрушить параметрическое ограничение.

Automation:

•[ksConstraintParam](ksconstraintparam.md) \- Интерфейс параметров для параметрических ограничений.

Методы:

•[ksDocument2D::ksSetObjConstraint](ksdocument2d_kssetobjconstraint.md) \- Установить параметрическое ограничение.

•[ksDocument2D::ksDestroyObjConstraint](ksdocument2d_ksdestroyobjconstraint.md) \- Разрушить параметрическое ограничение.

2\. В API5 нельзя создать или получить ограничения следующих типов:

•Ассоциативная связь.

•Размер с переменной.

•Фиксированный размер.

Подразделы:

[IParametriticConstraint - свойства ](iparametriticconstraint_props.md)

[IParametriticConstraint - методы ](iparametriticconstraint_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |