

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс IInsert ](iinsert.md) > [IInsert - методы ](iinsert_methods.md) Edit - Редактировать элемент | Scroll [ [ [ ](ichecksum.md "К следующему разделу")](iinsert_methods.md "На уровень выше")](iinsert_delete.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Интерфейс...](iinsert.md)

Синтаксис Automation:

IKompasDocument* Edit();

Синтаксис COM:

HRESULT Edit ([out, retval] IKompasDocument** pVal);

Возвращаемое значение:

| Указатель на интерфейс [IKompasDocument](ikompasdocument.md) созданной вставки. |  |
| --- | --- |
  
Примечание:

Метод позволяет создать и добавить в библиотеку документ-вставку определенного типа. В библиотеки фрагментов можно вставлять фрагменты, в библиотеки моделей, как 3D модели, так и сборки. Имя вставки и папки в имени вставки отделяются символом "|".

Пример "детали|литье|фланец".

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |