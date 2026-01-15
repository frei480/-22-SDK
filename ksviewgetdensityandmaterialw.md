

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Вспомогательные построения ](cm1726712.md) > [Функции вычисления длин, расстояний, углов и МЦХ ](measures_fncts_common.md) ksViewGetDensityAndMaterialW - Выбрать из диалога плотность и наименование материала (Unicode) | Scroll [ [ [ ](readfragment.md "К следующему разделу")](measures_fncts_common.md "На уровень выше")](ksviewgetdensityandmaterial.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksViewGetDensityAndMaterial](kompasobject_ksviewgetdensityandmaterial.md).

Синтаксис:

double LIB_FUNC ksViewGetDensityAndMaterial (LPWSTR material, int sizeStr, void *HWindow);

Входные параметры:

| HWindow | \- дескриптор "родительского" окна, |
| --- | --- |
| sizeStr | \- размер строки material. |
  
Выходные параметры:

| material | \- наименование материала. |
| --- | --- |
  
Возвращаемое значение:

| плотность (г/куб.мм) | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Плотность выбирается из системного файла плотностей graphic.dns.

2\. При использовании ANSI следует использовать функцию [ksViewGetDensityAndMaterial](ksviewgetdensityandmaterial.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |