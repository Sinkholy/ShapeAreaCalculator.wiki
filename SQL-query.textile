SELECT p.name AS 'Имя продукта', 
       c.name AS 'Имя категории'
FROM product AS p
LEFT JOIN product_category
    ON product.product_id = product_category.product_id 
LEFT JOIN category AS c
    ON category.category_id = product_category.category_id