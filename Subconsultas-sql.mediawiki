# # Esquema de tablas de base de datos

-- Limpieza (si tu motor lo permite)
DROP TABLE IF EXISTS pagos;
DROP TABLE IF EXISTS items_pedido;
DROP TABLE IF EXISTS pedidos;
DROP TABLE IF EXISTS reviews;
DROP TABLE IF EXISTS productos;
DROP TABLE IF EXISTS categorias;
DROP TABLE IF EXISTS clientes;
DROP TABLE IF EXISTS vendedores;

-- 1) Clientes
CREATE TABLE clientes (
  cliente_id    INTEGER PRIMARY KEY,
  nombre        VARCHAR(80) NOT NULL,
  ciudad        VARCHAR(80) NOT NULL,
  fecha_alta    DATE NOT NULL
);

-- 2) Vendedores (para practicar ranking/condiciones por grupo)
CREATE TABLE vendedores (
  vendedor_id   INTEGER PRIMARY KEY,
  nombre        VARCHAR(80) NOT NULL,
  region        VARCHAR(80) NOT NULL
);

-- 3) Categorías
CREATE TABLE categorias (
  categoria_id  INTEGER PRIMARY KEY,
  nombre        VARCHAR(80) NOT NULL
);

-- 4) Productos
CREATE TABLE productos (
  producto_id   INTEGER PRIMARY KEY,
  categoria_id  INTEGER NOT NULL,
  vendedor_id   INTEGER NOT NULL,
  nombre        VARCHAR(120) NOT NULL,
  precio        DECIMAL(10,2) NOT NULL,
  stock         INTEGER NOT NULL,
  activo        BOOLEAN NOT NULL,
  FOREIGN KEY (categoria_id) REFERENCES categorias(categoria_id),
  FOREIGN KEY (vendedor_id)  REFERENCES vendedores(vendedor_id)
);

-- 5) Pedidos (cabecera)
CREATE TABLE pedidos (
  pedido_id     INTEGER PRIMARY KEY,
  cliente_id    INTEGER NOT NULL,
  fecha         DATE NOT NULL,
  estado        VARCHAR(20) NOT NULL, -- 'PAGADO', 'PENDIENTE', 'CANCELADO'
  FOREIGN KEY (cliente_id) REFERENCES clientes(cliente_id)
);

-- 6) Items del pedido (detalle)
CREATE TABLE items_pedido (
  pedido_id     INTEGER NOT NULL,
  producto_id   INTEGER NOT NULL,
  cantidad      INTEGER NOT NULL,
  precio_unit   DECIMAL(10,2) NOT NULL,
  PRIMARY KEY (pedido_id, producto_id),
  FOREIGN KEY (pedido_id)   REFERENCES pedidos(pedido_id),
  FOREIGN KEY (producto_id) REFERENCES productos(producto_id)
);

-- 7) Pagos (1..n por pedido, para subconsultas tipo "último pago", "suma pagos")
CREATE TABLE pagos (
  pago_id       INTEGER PRIMARY KEY,
  pedido_id     INTEGER NOT NULL,
  fecha_pago    DATE NOT NULL,
  metodo        VARCHAR(30) NOT NULL,  -- 'TARJETA', 'TRANSFERENCIA', 'EFECTIVO'
  monto         DECIMAL(10,2) NOT NULL,
  FOREIGN KEY (pedido_id) REFERENCES pedidos(pedido_id)
);

-- 8) Reviews (para EXISTS / correlacionadas / promedio por producto)
CREATE TABLE reviews (
  review_id     INTEGER PRIMARY KEY,
  producto_id   INTEGER NOT NULL,
  cliente_id    INTEGER NOT NULL,
  fecha         DATE NOT NULL,
  rating        INTEGER NOT NULL, -- 1..5
  comentario    VARCHAR(200),
  FOREIGN KEY (producto_id) REFERENCES productos(producto_id),
  FOREIGN KEY (cliente_id)  REFERENCES clientes(cliente_id)
);


# Diagrama relacional 

<img width="1536" height="1024" alt="ChatGPT Image 28 dic 2025, 19_16_56" src="https://github.com/user-attachments/assets/d0a8d428-8dcb-4cdb-89d7-64e75ec138be" />

