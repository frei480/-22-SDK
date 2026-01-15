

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationDescription ](ispecificationdescription.md) > [ISpecificationDescription - свойства ](ispecificationdescription_props.md) CurrentObject - Текущий объект спецификации (выделенный или редактируемый в таблице спецификации) | Scroll [ [ [ ](ispecificationdescription_delegatemode.md "К следующему разделу")](ispecificationdescription_props.md "На уровень выше")](ispecificationdescription_commentobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationdescription.md)

Тип данных: указатель на интерфейс [ISpecificationObject](ispecificationobject.md) объекта спецификации.

Синтаксис Automation:

| CurrentObject = iObject.CurrentObject | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.CurrentObject = CurrentObject | Установить свойство ([* ](1.md)) |
| CurrentObject = iObject.GetCurrentObject() | Получить свойство ([**](2.md)) |
| iObject.SetCurrentObject (CurrentObject) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_CurrentObject (&CurrentObject) | Получить свойство |
| --- | --- |
| iObject->put_CurrentObject (CurrentObject) | Установить свойство |
  
Примечание:

1\. С помощью данного свойства можно получить и установить текущий объект спецификации.

2\. В графическом документе или документе-модели метод работает, если открыто окно спецификации в подчиненном режиме.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |