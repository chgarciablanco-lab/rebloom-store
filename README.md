# Rebloom Store Concón

Tienda web de moda circular. Sitio estático (HTML) + Supabase (productos, fotos y login).

- `/` — tienda pública. Lee los productos visibles desde Supabase.
- `/admin` — panel para editar productos, precios, descripciones y fotos. Solo correos autorizados en la tabla `admins` pueden editar.

Para autorizar a otra persona: insertar su correo en `public.admins` en Supabase.
