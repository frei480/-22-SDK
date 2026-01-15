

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Ограничения ](bb2391397.md) > [Интерфейс IParametriticConstraint ](iparametriticconstraint.md) > [IParametriticConstraint - свойства ](iparametriticconstraint_props.md) Variable - Имя переменной | Scroll [ [ [ ](iparametriticconstraint_methods.md "К следующему разделу")](iparametriticconstraint_props.md "На уровень выше")](iparametriticconstraint_value.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iparametriticconstraint.md)

Тип данных: BSTR (строка)

Синтаксис Automation:

| Variable = iObject.Variable | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.Variable = Variable | Установить свойство ([* ](1.md)) |
| Variable = iObject.GetVariable() | Получить свойство ([**](2.md)) |
| iObject.SetVariable(Variable) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Variable = iObject->get_Variable() | Получить свойство |
| --- | --- |
| iObject->put_Variable(Variable) | Установить свойство |
  
Примечание:

1\. Свойство позволяет установить и получить имя переменной. Используется только для ограничения "Размер с переменной" (ksCDimWithVariable).

2\. При создании ограничения ksCDimWithVariable автоматически присваивается уникальное имя переменной. При установке своего имени нужно следить за уникальностью имени самостоятельно. Иначе ограничение не создастся и взведется ошибка "Ограничение создать нельзя. Недопустимое имя переменной."

3\. Изменение параметра возможно на этапе создания ограничения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |