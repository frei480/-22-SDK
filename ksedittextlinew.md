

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Простановка текстовых надписей ](cm1738402.md) > [Функции работы с текстовыми надписями и таблицами ](text_labels_fncts_common.md) ksEditTextLineW - Вызвать диалог редактирования сложноструктурированного текста (Unicode) | Scroll [ [ [ ](ksgettextalign.md "К следующему разделу")](text_labels_fncts_common.md "На уровень выше")](ksedittextline.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksEditTextLine](kompasobject_ksedittextline.md).

Синтаксис:

int LIB_FUNC ksEditTextLine (void *HWindow,

LPWSTRstr,

int sizeStr);

Входные параметры:

| HWindow | \- HWND окна, |
| --- | --- |
| sizeStr | \- размер строки str. |
  
Выходной параметр:

| str | \- строка текста. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- выход из диалога по кнопке OK, |
| --- | --- |
| 0 | \- выход из диалога по кнопке Отмена. |
  
Примечание.

При использовании ANSI следует использовать функцию [ksEditTextLine](ksedittextline.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |