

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


| » Нет разделов более высокого уровня « ksSetCriticalProcess - пример использования | Scroll |
| --- | --- |
  
reference pObj;

RequestInfo info;

double x, y;

memset(&info, 0, sizeof(info));

info.prompt = "Укажите объект";

int j =1;

while(j) {

if(YesNo("Включить критический режим?")==1)

ksSetCriticalProcess ();

j = Cursor(&info, &x ,&y, 0);

if(j && ExistObj(pObj = FindObj(x, y, 1e6))){

LightObj(pObj, 1);

Message("Выделили объект");

LightObj(pObj, 0);

}

int rez = ReturnResult();

Message(rez == etLibraryClose ? "принудительное завершение выполнения библиотеки"

: "Это не принудительное завершение");

if (rez != etLibraryClose)

j = YesNo("Продолжать?")==1;

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |