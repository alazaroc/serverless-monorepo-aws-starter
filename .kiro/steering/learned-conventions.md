---
inclusion: always
---

# Learned conventions

Reglas y correcciones aprendidas en este proyecto (migradas desde las lecciones globales de Kiro Crew el 2026-12-11).

<!-- lesson:lesson.8bcc90e52eb4 -->

- Al migrar un repo del starter de Alejandro de zod 3 a zod 4, el build rompe en backend/src/lib/zod-errors.ts (formatter de mensajes en espanol acoplado a la API de issues de zod 3) y en sub-crud.ts. Migracion zod3->zod4: codigos invalid_string->invalid_format, invalid_enum_value->invalid_value, invalid_date eliminado; campos received(->mirar input)/validation(->format)/type(->origin); path pasa a PropertyKey[]; ZodType<Output> ahora 2 generics ZodType<Out,In>; y z.infer de z.ZodTypeAny resuelve a unknown (no {} como zod3) rompiendo helpers genericos (Object.keys/spread/entries sobre body.data) -> fix narrowing 'const data = body.data as Record<string,unknown>'. Un cast 'as z.ZodType<...>' de un campo optional (digestDay) rompe la inferencia en zod4 marcandolo requerido; reemplazar por z.union de literales (que ademas valida de verdad en runtime). CUIDADO: zod puede estar declarado en >2 workspaces (read-worthy lo tenia en shared/backend/mcp-server/frontend); subir solo 2 deja el high residual porque el arbol npm hoistea una sola copia a la raiz.
