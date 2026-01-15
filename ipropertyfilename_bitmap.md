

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyFileName ](ipropertyfilename.md) > [IPropertyFileName - свойства ](ipropertyfilename_props.md) Bitmap - Рисунок кнопки | Scroll [ [ [ ](ipropertyfilename_createopenbutton.md "К следующему разделу")](ipropertyfilename_props.md "На уровень выше")](ipropertyfilename_props.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Интерфейс...](ipropertyfilename.md)

Тип данных: VARIANT (long или BSTR).

Синтаксис Automation:

| iObject.Bitmap = Bitmap | Установить свойство ([* ](1.md)) |
| --- | --- |
| iObject.SetBitmap (Bitmap) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->put_Bitmap (CreateOpenButton) | Установить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для записи.

2\. Позволяет задать изображение для кнопки вызова диалога открытия файла.

3\. Изображение можно задать в виде идентификаторов в ресурсе dll-модуля (тип данных long) или в виде полного пути к bmp-файлу рисунка (тип данных BSTR).

4\. Если изображение задается в виде идентификатора, то обязательно должен быть задан dll-модуль, в ресурсах которого лежат эти рисунки (см. [ResModule](ipropertyfilename_resmodule.md)).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |