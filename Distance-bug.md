`unit->dword54` defines what unit will do 13 means shot with autocast spell, 3 means to shoot with staff

`unit->ptr1C4->byte9` defines what will be in `unit->dword54` in `005A9C58`
if unit->ptr1C4->byte9 == 1 - > unit->dword54 = 3
if unit->ptr1C4->byte9 == 2 - > unit->dword54 = 13