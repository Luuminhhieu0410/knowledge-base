# Elasticsearch 

---

# 1. Elasticsearch là gì?

Elasticsearch là một **search engine** và **analytics engine**.

Nó thường dùng để:

- Search sản phẩm
- Search bài viết
- Search log
- Search tài liệu PDF/CSV/HTML
- Full-text search
- Autocomplete
- Filter + sort dữ liệu lớn
- Aggregation giống `GROUP BY`
- Vector search cho RAG
- Hybrid search: keyword search + 


 search

## Cách nhớ đơn giản

Đừng nghĩ Elasticsearch là database chính.

Hãy nghĩ:

```text
Database chính: PostgreSQL / MySQL / MongoDB
        |
        | sync data
        v
Elasticsearch: phục vụ search cực nhanh
```

Ví dụ:

```text
PostgreSQL lưu đơn hàng, user, payment
Elasticsearch lưu dữ liệu cần search: product, document, log, article
```

---

# 2. So sánh Elasticsearch với SQL

| SQL | Elasticsearch | Ghi nhớ |
|---|---|---|
| Database | Cluster | Một cụm Elasticsearch |
| Table | Index | Nơi chứa document |
| Row | Document | Một bản ghi JSON |
| Column | Field | Thuộc tính trong document |
| Schema | Mapping | Định nghĩa kiểu dữ liệu |
| Index trong SQL | Inverted Index | Cấu trúc giúp search nhanh |
| SELECT | Search API | Truy vấn dữ liệu |
| WHERE | Query / Filter | Điều kiện lọc |
| GROUP BY | Aggregation | Tổng hợp dữ liệu |
| ORDER BY | Sort | Sắp xếp |
| LIKE `%abc%` | match query | Full-text search |

Ví dụ SQL:

```sql
SELECT * FROM products
WHERE title LIKE '%iphone%'
AND price BETWEEN 500 AND 1500
ORDER BY price DESC;
```

Elasticsearch tương đương:

```json
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "title": "iphone"
          }
        }
      ],
      "filter": [
        {
          "range": {
            "price": {
              "gte": 500,
              "lte": 1500
            }
          }
        }
      ]
    }
  },
  "sort": [
    {
      "price": "desc"
    }
  ]
}
```

---

# 3. Elasticsearch khác database thường ở đâu?

Database thường tối ưu cho:

```text
Insert / Update / Transaction / Relation / Consistency
```

Elasticsearch tối ưu cho:

```text
Search / Ranking / Filter / Aggregation / Text analysis
```

## Ví dụ

Với MySQL:

```sql
SELECT * FROM products WHERE title LIKE '%iphone charger cable%';
```

Nếu data lớn, query này có thể chậm.

Với Elasticsearch, dữ liệu đã được phân tích thành token:

```text
iPhone Charger Cable
        |
        v
iphone
charger
cable
```

Sau đó ES tạo inverted index:

```text
iphone  -> doc1, doc5, doc9
charger -> doc1, doc2, doc7
cable   -> doc1, doc3, doc8
```

Khi search `iphone charger`, ES không scan từng dòng như LIKE thông thường. Nó tra trong inverted index.

---

# 4. Khái niệm cốt lõi cần nhớ

## 4.1 Cluster

Cluster là một cụm Elasticsearch gồm một hoặc nhiều node.

```text
Cluster
 ├── Node 1
 ├── Node 2
 └── Node 3
```

Nếu học local/dev, bạn có thể chỉ cần 1 node.

## 4.2 Node

Node là một instance Elasticsearch đang chạy.

Ví dụ chạy Docker một container Elasticsearch tức là có 1 node.

## 4.3 Index

Index giống table trong SQL.

Ví dụ:

```text
products
articles
users
documents
logs-2026-06
```

Tạo index:

```json
PUT /products
```

## 4.4 Document

Document giống một row, nhưng ở dạng JSON.

```json
POST /products/_doc/1
{
  "title": "iPhone 16 Pro Max",
  "price": 1199,
  "brand": "Apple",
  "tags": ["phone", "ios", "premium"]
}
```

## 4.5 Field

Field giống column.

```json
{
  "title": "iPhone 16 Pro Max",
  "price": 1199,
  "brand": "Apple"
}
```

Ở đây có các field:

```text
title
price
brand
```

## 4.6 Mapping

Mapping giống schema.

Ví dụ:

```json
PUT /products
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text"
      },
      "brand": {
        "type": "keyword"
      },
      "price": {
        "type": "float"
      },
      "createdAt": {
        "type": "date"
      }
    }
  }
}
```

Cách nhớ:

```text
text    -> dùng để full-text search
keyword -> dùng để filter, sort, aggregation chính xác
float   -> số thập phân
integer -> số nguyên
date    -> ngày tháng
boolean -> true/false
```

---

# 5. Text vs Keyword — phần cực quan trọng

Đây là một trong những phần dễ sai nhất khi học Elasticsearch.

## text

`text` dùng cho full-text search.

Ví dụ:

```json
"title": {
  "type": "text"
}
```

Dữ liệu:

```text
Apple iPhone 16 Pro Max
```

Sẽ được analyzer tách thành:

```text
apple
iphone
16
pro
max
```

Phù hợp để search:

```text
iphone pro
apple phone
```

## keyword

`keyword` dùng cho giá trị chính xác.

Ví dụ:

```json
"brand": {
  "type": "keyword"
}
```

Dữ liệu:

```text
Apple iPhone 16 Pro Max
```

Sẽ giữ nguyên toàn bộ chuỗi.

Phù hợp để:

```text
filter brand = Apple
sort by status
aggregation by category
```

## So sánh dễ nhớ

| Nhu cầu | Dùng type |
|---|---|
| Search câu, đoạn, từ gần đúng | text |
| Filter chính xác | keyword |
| Sort | keyword / number / date |
| Aggregation | keyword / number / date |
| Full-text search | text |
| ID, slug, status, enum | keyword |

## Ví dụ sai thường gặp

Mapping:

```json
"status": {
  "type": "text"
}
```

Sau đó query:

```json
{
  "term": {
    "status": "ORDER_PAID"
  }
}
```

Có thể không ra kết quả như mong muốn vì `text` bị analyzer xử lý.

Nên dùng:

```json
"status": {
  "type": "keyword"
}
```

---

# 6. Analyzer là gì?

Analyzer là bộ xử lý text trước khi đưa vào index.

Ví dụ:

```text
"The Quick Brown Foxes"
```

Analyzer có thể biến thành:

```text
the
quick
brown
foxes
```

Hoặc lowercase:

```text
the
quick
brown
foxes
```

Hoặc bỏ stop words:

```text
quick
brown
foxes
```

## Pipeline đơn giản

```text
Input text
   |
   v
Tokenizer
   |
   v
Token filters
   |
   v
Tokens được index
```

## Ví dụ dùng API analyze

```json
POST /_analyze
{
  "analyzer": "standard",
  "text": "I love Elasticsearch Search Engine"
}
```

Kết quả concept:

```text
i
love
elasticsearch
search
engine
```

## Vì sao analyzer quan trọng?

Vì query cũng bị analyze.

Khi bạn search:

```text
Elasticsearch Search
```

ES cũng phân tích thành:

```text
elasticsearch
search
```

Rồi đem token đó đi tìm.

---

# 7. Inverted Index — trái tim của Elasticsearch

SQL thường tìm theo row.

Elasticsearch tìm theo token.

Ví dụ có 3 document:

```json
{
  "id": 1,
  "title": "iPhone charger cable"
}
```

```json
{
  "id": 2,
  "title": "Samsung fast charger"
}
```

```json
{
  "id": 3,
  "title": "iPhone leather case"
}
```

ES tạo inverted index:

```text
iphone  -> doc1, doc3
charger -> doc1, doc2
cable   -> doc1
samsung -> doc2
fast    -> doc2
leather -> doc3
case    -> doc3
```

Search:

```text
iphone charger
```

ES thấy:

```text
iphone  -> doc1, doc3
charger -> doc1, doc2
```

Doc1 có cả 2 token nên score cao hơn.

---

# 8. Scoring là gì?

Trong SQL, kết quả thường không có độ liên quan.

Trong Elasticsearch, mỗi kết quả có `_score`.

Ví dụ:

```json
{
  "hits": [
    {
      "_score": 12.5,
      "_source": {
        "title": "iPhone charger cable"
      }
    },
    {
      "_score": 8.2,
      "_source": {
        "title": "iPhone leather case"
      }
    }
  ]
}
```

Cách hiểu:

```text
_score càng cao -> document càng liên quan với query
```

Elasticsearch mặc định dùng BM25 để tính score.

Bạn không cần hiểu công thức lúc đầu. Chỉ cần nhớ:

```text
Từ khóa xuất hiện đúng field quan trọng -> score cao
Từ khóa hiếm hơn -> score thường cao hơn
Document match nhiều token hơn -> score cao hơn
```

---

# 9. CRUD cơ bản

## Tạo index

```json
PUT /products
```

## Tạo index có mapping

```json
PUT /products
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text"
      },
      "brand": {
        "type": "keyword"
      },
      "price": {
        "type": "float"
      },
      "inStock": {
        "type": "boolean"
      },
      "createdAt": {
        "type": "date"
      }
    }
  }
}
```

## Thêm document

```json
POST /products/_doc/1
{
  "title": "iPhone 16 Pro Max",
  "brand": "Apple",
  "price": 1199,
  "inStock": true,
  "createdAt": "2026-06-28"
}
```

## Lấy document theo id

```json
GET /products/_doc/1
```

## Update document

```json
POST /products/_update/1
{
  "doc": {
    "price": 1099
  }
}
```

## Xóa document

```json
DELETE /products/_doc/1
```

## Xóa index

```json
DELETE /products
```

---

# 10. Query cơ bản

## 10.1 match query

Dùng cho full-text search.

```json
GET /products/_search
{
  "query": {
    "match": {
      "title": "iphone pro"
    }
  }
}
```

Cách hiểu:

```text
Tìm document có title liên quan đến iphone pro
```

## 10.2 term query

Dùng cho exact match, thường dùng với `keyword`.

```json
GET /products/_search
{
  "query": {
    "term": {
      "brand": "Apple"
    }
  }
}
```

Cách hiểu:

```text
brand phải đúng bằng Apple
```

## So sánh match và term

| Query | Dùng cho | Có analyze query không? |
|---|---|---|
| match | text search | Có |
| term | exact value | Không |

Ví dụ:

```json
"title": "iPhone 16 Pro Max"
```

Nếu dùng `match`:

```json
{
  "match": {
    "title": "iphone"
  }
}
```

Có thể ra.

Nếu dùng `term` trên field `title` kiểu `text`:

```json
{
  "term": {
    "title": "iPhone 16 Pro Max"
  }
}
```

Dễ không ra như mong muốn vì `title` đã bị tách token.

---

# 11. Bool query — query quan trọng nhất

`bool` giống cách kết hợp nhiều điều kiện.

```json
GET /products/_search
{
  "query": {
    "bool": {
      "must": [],
      "should": [],
      "filter": [],
      "must_not": []
    }
  }
}
```

## Cách nhớ

| Bool clause | Giống SQL | Có ảnh hưởng score? | Ý nghĩa |
|---|---|---|---|
| must | AND | Có | Bắt buộc match |
| should | OR / ưu tiên | Có | Nên match, match thì score cao hơn |
| filter | WHERE exact | Không | Lọc cứng, cache tốt |
| must_not | NOT | Không | Loại trừ |

## Ví dụ

Yêu cầu:

```text
Tìm product có title liên quan iphone
brand là Apple
price từ 500 đến 1500
còn hàng
không lấy hàng refurbished
```

Query:

```json
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "title": "iphone"
          }
        }
      ],
      "filter": [
        {
          "term": {
            "brand": "Apple"
          }
        },
        {
          "range": {
            "price": {
              "gte": 500,
              "lte": 1500
            }
          }
        },
        {
          "term": {
            "inStock": true
          }
        }
      ],
      "must_not": [
        {
          "term": {
            "condition": "refurbished"
          }
        }
      ]
    }
  }
}
```

## Khi nào dùng must, khi nào dùng filter?

Dùng `must` khi điều kiện cần tính liên quan.

```json
{
  "match": {
    "title": "iphone"
  }
}
```

Dùng `filter` khi điều kiện chỉ là lọc chính xác.

```json
{
  "term": {
    "brand": "Apple"
  }
}
```

```json
{
  "range": {
    "price": {
      "gte": 500
    }
  }
}
```

Cách nhớ:

```text
must   -> search, tính score
filter -> lọc, không cần score
```

---

# 12. Range query

Dùng cho số hoặc ngày.

```json
GET /products/_search
{
  "query": {
    "range": {
      "price": {
        "gte": 100,
        "lte": 500
      }
    }
  }
}
```

Ý nghĩa:

```text
price >= 100 AND price <= 500
```

Các toán tử:

| Elasticsearch | SQL |
|---|---|
| gt | > |
| gte | >= |
| lt | < |
| lte | <= |

Ví dụ ngày:

```json
GET /logs/_search
{
  "query": {
    "range": {
      "createdAt": {
        "gte": "2026-06-01",
        "lte": "2026-06-28"
      }
    }
  }
}
```

---

# 13. Sort

```json
GET /products/_search
{
  "query": {
    "match": {
      "title": "iphone"
    }
  },
  "sort": [
    {
      "price": "asc"
    }
  ]
}
```

Sort theo liên quan mặc định là `_score`.

```json
GET /products/_search
{
  "query": {
    "match": {
      "title": "iphone"
    }
  },
  "sort": [
    {
      "_score": "desc"
    }
  ]
}
```

Lưu ý:

```text
Không nên sort trực tiếp trên field text.
Nên sort trên keyword, number, date.
```

---

# 14. Pagination

## Cách đơn giản: from + size

```json
GET /products/_search
{
  "from": 0,
  "size": 10,
  "query": {
    "match": {
      "title": "iphone"
    }
  }
}
```

Page 2:

```json
GET /products/_search
{
  "from": 10,
  "size": 10,
  "query": {
    "match": {
      "title": "iphone"
    }
  }
}
```

## Vấn đề

`from + size` không tốt cho deep pagination.

Ví dụ:

```json
{
  "from": 100000,
  "size": 10
}
```

Elasticsearch vẫn phải xử lý rất nhiều kết quả phía trước.

## Cách tốt hơn: search_after

Dùng cho infinite scroll hoặc dữ liệu lớn.

```json
GET /products/_search
{
  "size": 10,
  "query": {
    "match": {
      "title": "iphone"
    }
  },
  "sort": [
    {
      "price": "asc"
    },
    {
      "_id": "asc"
    }
  ],
  "search_after": [999, "product_123"]
}
```

Cách nhớ:

```text
from + size     -> page nhỏ, admin table, đơn giản
search_after    -> infinite scroll, data lớn
```

---

# 15. Aggregation — giống GROUP BY

SQL:

```sql
SELECT brand, COUNT(*)
FROM products
GROUP BY brand;
```

Elasticsearch:

```json
GET /products/_search
{
  "size": 0,
  "aggs": {
    "brands": {
      "terms": {
        "field": "brand"
      }
    }
  }
}
```

Kết quả concept:

```json
{
  "aggregations": {
    "brands": {
      "buckets": [
        {
          "key": "Apple",
          "doc_count": 100
        },
        {
          "key": "Samsung",
          "doc_count": 80
        }
      ]
    }
  }
}
```

## Average price

SQL:

```sql
SELECT AVG(price) FROM products;
```

ES:

```json
GET /products/_search
{
  "size": 0,
  "aggs": {
    "avg_price": {
      "avg": {
        "field": "price"
      }
    }
  }
}
```

## Group by brand + average price

SQL:

```sql
SELECT brand, AVG(price)
FROM products
GROUP BY brand;
```

ES:

```json
GET /products/_search
{
  "size": 0,
  "aggs": {
    "brands": {
      "terms": {
        "field": "brand"
      },
      "aggs": {
        "avg_price": {
          "avg": {
            "field": "price"
          }
        }
      }
    }
  }
}
```

---

# 16. Bulk API

Bulk dùng để insert/update/delete nhiều document một lần.

Không nên insert từng document nếu data lớn.

## Ví dụ bulk insert

```json
POST /_bulk
{ "index": { "_index": "products", "_id": "1" } }
{ "title": "iPhone 16", "brand": "Apple", "price": 999 }
{ "index": { "_index": "products", "_id": "2" } }
{ "title": "Samsung Galaxy S26", "brand": "Samsung", "price": 899 }
```

Lưu ý format bulk:

```text
Mỗi action 1 dòng
Mỗi data 1 dòng
Cuối file nên có newline
```

Cách nhớ:

```text
_bulk = gửi nhiều thao tác trong một request
```

---

# 17. Refresh là gì?

Khi insert document vào Elasticsearch, document có thể chưa search được ngay lập tức.

Vì ES có cơ chế refresh.

```text
Index document
   |
   | chờ refresh
   v
Searchable
```

Mặc định thường gần real-time, không phải real-time tuyệt đối.

Nếu test mà insert xong search chưa thấy, có thể dùng:

```json
POST /products/_refresh
```

Hoặc khi index:

```json
POST /products/_doc/1?refresh=true
{
  "title": "iPhone 16"
}
```

Nhưng production không nên lạm dụng `refresh=true` vì ảnh hưởng performance.

---

# 18. Nested object

Giả sử product có variants:

```json
{
  "title": "T-Shirt",
  "variants": [
    {
      "color": "red",
      "size": "M"
    },
    {
      "color": "blue",
      "size": "L"
    }
  ]
}
```

Nếu mapping thường, ES có thể flatten object, gây query sai logic.

Ví dụ query:

```text
color = red AND size = L
```

Có thể match sai vì:

```text
red thuộc variant 1
L thuộc variant 2
```

Nếu muốn giữ quan hệ trong từng item của array, dùng `nested`.

Mapping:

```json
PUT /products
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text"
      },
      "variants": {
        "type": "nested",
        "properties": {
          "color": {
            "type": "keyword"
          },
          "size": {
            "type": "keyword"
          }
        }
      }
    }
  }
}
```

Query nested:

```json
GET /products/_search
{
  "query": {
    "nested": {
      "path": "variants",
      "query": {
        "bool": {
          "filter": [
            {
              "term": {
                "variants.color": "red"
              }
            },
            {
              "term": {
                "variants.size": "M"
              }
            }
          ]
        }
      }
    }
  }
}
```

Cách nhớ:

```text
Array object cần query đúng từng object -> nested
Object bình thường chỉ để hiển thị -> object thường
```

---

# 19. Multi-field

Một field có thể vừa dùng `text`, vừa dùng `keyword`.

Mapping:

```json
PUT /products
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "fields": {
          "keyword": {
            "type": "keyword"
          }
        }
      }
    }
  }
}
```

Lúc này:

```text
title          -> dùng full-text search
title.keyword  -> dùng exact match / sort / aggregation
```

Search:

```json
GET /products/_search
{
  "query": {
    "match": {
      "title": "iphone"
    }
  }
}
```

Sort:

```json
GET /products/_search
{
  "query": {
    "match_all": {}
  },
  "sort": [
    {
      "title.keyword": "asc"
    }
  ]
}
```

---

# 20. match_all

Lấy tất cả document.

```json
GET /products/_search
{
  "query": {
    "match_all": {}
  }
}
```

Thường dùng kèm filter/sort/pagination.

---

# 21. exists query

Tìm document có field nào đó.

```json
GET /products/_search
{
  "query": {
    "exists": {
      "field": "imageUrl"
    }
  }
}
```

Tìm document không có imageUrl:

```json
GET /products/_search
{
  "query": {
    "bool": {
      "must_not": [
        {
          "exists": {
            "field": "imageUrl"
          }
        }
      ]
    }
  }
}
```

---

# 22. Source filtering

Chỉ lấy vài field cần thiết.

```json
GET /products/_search
{
  "_source": ["title", "price", "brand"],
  "query": {
    "match": {
      "title": "iphone"
    }
  }
}
```

Cách nhớ:

```text
_source giống SELECT column trong SQL
```

SQL:

```sql
SELECT title, price, brand FROM products;
```

ES:

```json
{
  "_source": ["title", "price", "brand"]
}
```

---

# 23. Highlight

Highlight dùng để bôi phần text match query.

```json
GET /products/_search
{
  "query": {
    "match": {
      "description": "fast charging"
    }
  },
  "highlight": {
    "fields": {
      "description": {}
    }
  }
}
```

Kết quả concept:

```json
{
  "highlight": {
    "description": [
      "Support <em>fast</em> <em>charging</em> for iPhone"
    ]
  }
}
```

Dùng cho UI search rất hợp.

---

# 24. Autocomplete

Có nhiều cách làm autocomplete.

Cách dễ hiểu: dùng `search_as_you_type`.

Mapping:

```json
PUT /products
{
  "mappings": {
    "properties": {
      "title": {
        "type": "search_as_you_type"
      }
    }
  }
}
```

Query:

```json
GET /products/_search
{
  "query": {
    "multi_match": {
      "query": "iph pro",
      "type": "bool_prefix",
      "fields": [
        "title",
        "title._2gram",
        "title._3gram"
      ]
    }
  }
}
```

Cách nhớ:

```text
Autocomplete đơn giản -> search_as_you_type
Autocomplete custom mạnh hơn -> edge_ngram analyzer
```

---

# 25. Fuzziness — search sai chính tả

Ví dụ user gõ:

```text
iphnoe
```

Muốn vẫn ra:

```text
iphone
```

Query:

```json
GET /products/_search
{
  "query": {
    "match": {
      "title": {
        "query": "iphnoe",
        "fuzziness": "AUTO"
      }
    }
  }
}
```

Không nên lạm dụng fuzziness vì có thể chậm và ra kết quả rộng quá.

---

# 26. Boost field

Ví dụ search product, bạn muốn match title quan trọng hơn description.

```json
GET /products/_search
{
  "query": {
    "multi_match": {
      "query": "iphone charger",
      "fields": [
        "title^3",
        "description",
        "brand^2"
      ]
    }
  }
}
```

Cách nhớ:

```text
field^3 = field này quan trọng gấp 3 lần
```

---

# 27. Minimum should match

Query:

```text
iphone fast charger cable
```

Bạn có thể yêu cầu document phải match ít nhất vài token.

```json
GET /products/_search
{
  "query": {
    "match": {
      "title": {
        "query": "iphone fast charger cable",
        "minimum_should_match": "75%"
      }
    }
  }
}
```

Cách hiểu:

```text
Không cần match 100%, nhưng phải đủ liên quan
```

---

# 28. Vector Search cho RAG

Trong RAG, bạn thường có flow:

```text
Document
   |
   v
Chunk
   |
   v
Embedding
   |
   v
Elasticsearch dense_


   |
   v
Vector search
   |
   v
Top K chunks
   |
   v
LLM answer with citations
```

## Mapping vector

Ví dụ embedding 1536 chiều:

```json
PUT /document_chunks
{
  "mappings": {
    "properties": {
      "content": {
        "type": "text"
      },
      "sourceId": {
        "type": "keyword"
      },
      "page": {
        "type": "integer"
      },
      "embedding": {
        "type": "dense_vector",
        "dims": 1536,
        "index": true,
        "similarity": "cosine"
      }
    }
  }
}
```

## Document chunk example

```json
POST /document_chunks/_doc/chunk_1
{
  "content": "Elasticsearch is a distributed search and analytics engine.",
  "sourceId": "pdf_123",
  "page": 1,
  "embedding": [0.012, -0.034, 0.055]
}
```

Ví dụ trên rút gọn embedding. Thực tế vector có 1536 hoặc số chiều tùy model.

## KNN search concept

```json
GET /document_chunks/_search
{
  "knn": {
    "field": "embedding",
    "query_vector": [0.01, -0.02, 0.03],
    "k": 5,
    "num_candidates": 100
  },
  "_source": ["content", "sourceId", "page"]
}
```

Cách nhớ:

```text
k              -> lấy top bao nhiêu kết quả
num_candidates -> ES xét trước bao nhiêu candidate
```

---

# 29. Keyword search vs Vector search

| Loại search | Mạnh ở đâu | Yếu ở đâu |
|---|---|---|
| Keyword / BM25 | Từ khóa chính xác, tên riêng, mã sản phẩm, filter | Không hiểu ngữ nghĩa sâu |
| Vector search | Hiểu ý nghĩa tương đồng | Dễ sai với số liệu, mã, exact keyword |

Ví dụ:

Query:

```text
refund policy
```

Keyword search tốt nếu document có đúng chữ `refund policy`.

Vector search vẫn có thể tìm được đoạn:

```text
Customers can return items within 30 days and receive their money back.
```

Dù không có đúng từ `refund policy`.

Nhưng với query:

```text
Order ID AVA-2026-001
```

Keyword search thường tốt hơn vector search.

---

# 30. Hybrid Search

Hybrid search = keyword search + vector search.

```text
BM25 keyword result
        +
Vector semantic result
        |
        v
Merge / RRF / rerank
```

## Vì sao cần hybrid?

Vì RAG chỉ dùng vector có thể miss keyword quan trọng.

Ví dụ:

```text
Query: Prisma P1014
```

Vector có thể hiểu chung chung là lỗi Prisma, nhưng keyword `P1014` rất quan trọng.

Keyword search sẽ bắt chính xác `P1014` tốt hơn.

## Cách nhớ

```text
Keyword search -> bắt chữ
Vector search  -> bắt ý
Hybrid search  -> bắt cả chữ và ý
```

---

# 31. RRF là gì?

RRF = Reciprocal Rank Fusion.

Nó dùng để gộp nhiều danh sách kết quả.

Ví dụ keyword search trả:

```text
A rank 1
B rank 2
C rank 3
```

Vector search trả:

```text
B rank 1
D rank 2
A rank 3
```

RRF sẽ tính điểm dựa trên thứ hạng, không cần score gốc cùng scale.

Kết quả có thể là:

```text
B
A
D
C
```

Cách nhớ:

```text
RRF không quan tâm score tuyệt đối.
Nó quan tâm document đứng hạng mấy trong từng nguồn search.
```

RRF rất hợp khi gộp:

```text
BM25 result + vector result
```

---

# 32. Reranker

Reranker là bước xếp hạng lại kết quả sau retrieval.

Flow:

```text
Search lấy top 50 chunks
        |
        v
Reranker chấm lại độ liên quan
        |
        v
Lấy top 5 chunks tốt nhất
        |
        v
Đưa vào LLM
```

So sánh:

| Bước | Mục tiêu |
|---|---|
| Retrieval | Lấy nhanh candidate có thể liên quan |
| Reranking | Chọn lại candidate liên quan nhất |

Cách nhớ:

```text
Retriever = bốc ứng viên
Reranker = phỏng vấn lại ứng viên
```

---

# 33. Elasticsearch trong RAG nên lưu gì?

Một chunk nên có:

```json
{
  "id": "chunk_001",
  "workspaceId": "workspace_1",
  "sourceId": "pdf_123",
  "sourceType": "pdf",
  "title": "Elasticsearch Guide.pdf",
  "content": "Elasticsearch is a distributed search engine...",
  "page": 5,
  "chunkIndex": 10,
  "tokenCount": 350,
  "embedding": [0.01, -0.02, 0.03],
  "createdAt": "2026-06-28T10:00:00Z"
}
```

Mapping gợi ý:

```json
PUT /rag_chunks
{
  "mappings": {
    "properties": {
      "workspaceId": {
        "type": "keyword"
      },
      "sourceId": {
        "type": "keyword"
      },
      "sourceType": {
        "type": "keyword"
      },
      "title": {
        "type": "text",
        "fields": {
          "keyword": {
            "type": "keyword"
          }
        }
      },
      "content": {
        "type": "text"
      },
      "page": {
        "type": "integer"
      },
      "chunkIndex": {
        "type": "integer"
      },
      "tokenCount": {
        "type": "integer"
      },
      "embedding": {
        "type": "dense_vector",
        "dims": 1536,
        "index": true,
        "similarity": "cosine"
      },
      "createdAt": {
        "type": "date"
      }
    }
  }
}
```

---

# 34. Query RAG có filter workspace

Trong app multi-user/multi-workspace, luôn filter theo workspace.

```json
GET /rag_chunks/_search
{
  "knn": {
    "field": "embedding",
    "query_vector": [0.01, -0.02, 0.03],
    "k": 5,
    "num_candidates": 100,
    "filter": {
      "term": {
        "workspaceId": "workspace_1"
      }
    }
  },
  "_source": ["content", "sourceId", "title", "page", "chunkIndex"]
}
```

Cách nhớ:

```text
RAG nhiều user mà quên workspace filter = leak data
```

---

# 35. Elasticsearch với NestJS

Cài package:

```bash
npm install @elastic/elasticsearch
```

Service đơn giản:

```ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { Client } from '@elastic/elasticsearch';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class ElasticsearchService implements OnModuleInit {
  private client!: Client;

  constructor(private readonly configService: ConfigService) {}

  onModuleInit() {
    this.client = new Client({
      node: this.configService.get<string>('ELASTICSEARCH_URL'),
      auth: {
        username: this.configService.get<string>('ELASTICSEARCH_USERNAME') || '',
        password: this.configService.get<string>('ELASTICSEARCH_PASSWORD') || '',
      },
      tls: {
        rejectUnauthorized: false,
      },
    });
  }

  getClient() {
    return this.client;
  }
}
```

Search product:

```ts
async searchProducts(keyword: string) {
  const response = await this.elasticsearchService.getClient().search({
    index: 'products',
    query: {
      bool: {
        must: [
          {
            match: {
              title: keyword,
            },
          },
        ],
        filter: [
          {
            term: {
              inStock: true,
            },
          },
        ],
      },
    },
  });

  return response.hits.hits.map((hit) => ({
    id: hit._id,
    score: hit._score,
    ...hit._source,
  }));
}
```

Bulk index:

```ts
async bulkIndexProducts(products: Array<any>) {
  const operations = products.flatMap((product) => [
    {
      index: {
        _index: 'products',
        _id: product.id,
      },
    },
    product,
  ]);

  const result = await this.elasticsearchService.getClient().bulk({
    refresh: false,
    operations,
  });

  if (result.errors) {
    // handle partial errors
  }

  return result;
}
```

---

# 36. Đồng bộ DB sang Elasticsearch

Pattern thường dùng:

```text
User tạo/sửa product
        |
        v
PostgreSQL/MySQL update thành công
        |
        v
Publish job/event
        |
        v
Worker sync Elasticsearch
```

Ví dụ:

```text
API create product
  -> save DB
  -> add BullMQ job sync-product-to-es
  -> worker index product to ES
```

Không nên coi ES là nguồn dữ liệu chính cho transaction.

Cách nhớ:

```text
Database = source of truth
Elasticsearch = search projection
```

---

# 37. Eventual consistency

Vì DB và ES thường sync async, có thể xảy ra:

```text
Product vừa update DB xong
ES chưa sync kịp
Search vẫn thấy data cũ trong vài giây
```

Đây gọi là eventual consistency.

Cách xử lý:

- Với màn detail quan trọng: đọc từ DB
- Với search/list: đọc từ ES
- Dùng queue retry khi sync fail
- Có job reindex toàn bộ khi cần

---

# 38. Reindex là gì?

Reindex là tạo index mới từ data cũ.

Khi nào cần reindex?

- Đổi mapping field quan trọng
- Đổi analyzer
- Đổi cấu trúc document
- Cần rebuild dữ liệu từ DB

Ví dụ:

```text
products_v1
products_v2
```

Flow an toàn:

```text
1. Tạo products_v2 với mapping mới
2. Bulk index data từ DB vào products_v2
3. Test products_v2
4. Đổi alias products_current từ v1 sang v2
5. Xóa v1 khi chắc chắn
```

---

# 39. Alias

Alias giống tên trỏ đến index thật.

```text
products_current -> products_v1
```

Sau reindex:

```text
products_current -> products_v2
```

App chỉ query:

```text
products_current
```

Không cần biết đang là v1 hay v2.

Tạo alias:

```json
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "products_v1",
        "alias": "products_current"
      }
    }
  ]
}
```

Switch alias:

```json
POST /_aliases
{
  "actions": [
    {
      "remove": {
        "index": "products_v1",
        "alias": "products_current"
      }
    },
    {
      "add": {
        "index": "products_v2",
        "alias": "products_current"
      }
    }
  ]
}
```

---

# 40. Shard và Replica

Index được chia thành shard.

```text
products index
 ├── shard 0
 ├── shard 1
 └── shard 2
```

Replica là bản sao của shard.

```text
Primary shard 0
Replica shard 0
```

## Cách nhớ

| Khái niệm | Ý nghĩa |
|---|---|
| Primary shard | Mảnh dữ liệu chính |
| Replica shard | Bản sao để tăng availability/search throughput |

Dev local thường không cần quan tâm quá sâu.

Production mới cần sizing shard cẩn thận.

---

# 41. Khi nào không nên dùng Elasticsearch?

Không nên dùng ES cho:

- Transaction chính
- Banking/payment consistency
- Quan hệ phức tạp kiểu join nhiều bảng
- Dữ liệu nhỏ mà SQL LIKE đã đủ
- Thay thế hoàn toàn PostgreSQL/MySQL

Ví dụ không nên:

```text
Trừ tiền ví user bằng Elasticsearch
```

Nên:

```text
Trừ tiền bằng PostgreSQL transaction
Sync transaction log sang ES để search/report
```

---

# 42. Lỗi tư duy phổ biến

## Lỗi 1: Xem Elasticsearch là database chính

Sai:

```text
Chỉ lưu product trong ES, không lưu DB
```

Đúng:

```text
DB lưu product chuẩn
ES lưu bản phục vụ search
```

## Lỗi 2: Dùng text cho field cần filter

Sai:

```json
"status": {
  "type": "text"
}
```

Đúng:

```json
"status": {
  "type": "keyword"
}
```

## Lỗi 3: Query term trên text field

Dễ không ra kết quả.

Nên dùng:

```text
match cho text
term cho keyword
```

## Lỗi 4: Quên filter workspace/user

Rất nguy hiểm trong RAG multi-user.

## Lỗi 5: Deep pagination bằng from quá lớn

Không nên:

```json
{
  "from": 100000,
  "size": 20
}
```

Nên cân nhắc:

```text
search_after
```

## Lỗi 6: Không dùng bulk khi index nhiều data

Sai:

```text
1 triệu products -> gửi 1 triệu request
```

Đúng:

```text
Chia batch, dùng _bulk
```

---

# 43. Roadmap học Elasticsearch dễ nhớ

## Giai đoạn 1: Nền tảng

Học:

```text
Index
Document
Field
Mapping
text vs keyword
Analyzer
Inverted index
```

Làm được:

```text
Tạo index
Insert document
Search cơ bản
```

## Giai đoạn 2: Query thực tế

Học:

```text
match
term
bool
filter
range
sort
pagination
_source
highlight
```

Làm được:

```text
Search product như e-commerce
Filter theo giá/brand/status
Sort và phân trang
```

## Giai đoạn 3: Aggregation

Học:

```text
terms aggregation
avg
sum
min
max
date histogram
nested aggregation cơ bản
```

Làm được:

```text
Facet filter
Dashboard đơn giản
Thống kê log/product
```

## Giai đoạn 4: Production

Học:

```text
bulk
refresh
alias
reindex
shard
replica
index lifecycle
monitoring
```

Làm được:

```text
Sync DB sang ES
Reindex an toàn
Scale search
```

## Giai đoạn 5: RAG/Search nâng cao

Học:

```text
dense_vector
knn search
hybrid search
RRF
reranker
metadata filter
chunking strategy
```

Làm được:

```text
Search tài liệu
RAG có citation
Hybrid retrieval giống NotebookLM cơ bản
```

---

# 44. Mini project nên làm để nhớ lâu

## Project: Product Search Engine

Data mẫu:

```json
{
  "id": "p1",
  "title": "iPhone 16 Pro Max 256GB",
  "description": "Apple smartphone with A-series chip and premium camera",
  "brand": "Apple",
  "category": "phone",
  "price": 1199,
  "tags": ["ios", "smartphone", "premium"],
  "inStock": true,
  "createdAt": "2026-06-28"
}
```

Tính năng nên làm:

1. Bulk import 10.000 products
2. Search theo title/description
3. Filter brand/category/price/inStock
4. Sort theo price/newest/relevance
5. Aggregation brand/category để làm facet
6. Highlight keyword match
7. Autocomplete title
8. Fuzzy search sai chính tả
9. Reindex bằng alias
10. Thêm vector search cho semantic product search

---

# 45. Mini project cho RAG

## Project: Document Search / NotebookLM mini

Data model:

```text
DocumentSource
 ├── id
 ├── workspaceId
 ├── title
 ├── type
 ├── filePath/originalUrl
 └── status

Chunk
 ├── id
 ├── workspaceId
 ├── sourceId
 ├── content
 ├── page
 ├── chunkIndex
 ├── embedding
 └── metadata
```

Flow ingest:

```text
Upload PDF
   |
   v
Extract text
   |
   v
Split chunks
   |
   v
Generate embeddings
   |
   v
Bulk index chunks to ES
```

Flow query:

```text
User question
   |
   v
Generate query embedding
   |
   v
Keyword search + vector search
   |
   v
RRF merge
   |
   v
Rerank optional
   |
   v
Top chunks
   |
   v
LLM answer with citations
```

---

# 46. Cheat sheet truy vấn nhanh

## Search text

```json
{
  "query": {
    "match": {
      "title": "iphone"
    }
  }
}
```

## Exact filter

```json
{
  "query": {
    "term": {
      "brand": "Apple"
    }
  }
}
```

## Bool query

```json
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "title": "iphone"
          }
        }
      ],
      "filter": [
        {
          "term": {
            "brand": "Apple"
          }
        }
      ]
    }
  }
}
```

## Range

```json
{
  "range": {
    "price": {
      "gte": 100,
      "lte": 500
    }
  }
}
```

## Aggregation

```json
{
  "size": 0,
  "aggs": {
    "brands": {
      "terms": {
        "field": "brand"
      }
    }
  }
}
```

## KNN vector

```json
{
  "knn": {
    "field": "embedding",
    "query_vector": [0.01, -0.02, 0.03],
    "k": 5,
    "num_candidates": 100
  }
}
```

---

# 47. Cách học nhanh nhất

Không học Elasticsearch bằng cách đọc docs từ đầu đến cuối.

Học theo bài toán:

```text
Bài toán 1: Search product
Bài toán 2: Filter + sort
Bài toán 3: Aggregation facet
Bài toán 4: Bulk index
Bài toán 5: Reindex alias
Bài toán 6: Vector search RAG
Bài toán 7: Hybrid search
```

Mỗi bài toán sẽ ép bạn học đúng phần cần học.

---

# 48. Công thức nhớ Elasticsearch trong 1 câu

```text
Elasticsearch = JSON documents + mapping + analyzer + inverted index + query DSL + scoring
```

Với RAG:

```text
Elasticsearch = BM25 keyword search + dense_vector semantic search + metadata filter
```

Với production:

```text
Database là source of truth, Elasticsearch là search projection.
```

---

# 49. Bảng tổng kết dễ nhớ

| Bạn muốn làm gì? | Elasticsearch dùng gì? |
|---|---|
| Search text | match / multi_match |
| Filter chính xác | term / terms |
| Filter số/ngày | range |
| Kết hợp điều kiện | bool |
| Không tính score | filter |
| Loại trừ | must_not |
| Group by | aggregation |
| Insert nhiều | bulk |
| Search theo ý nghĩa | dense_vector / knn |
| Search vừa chữ vừa ý | hybrid search |
| Gộp keyword + vector | RRF |
| Xếp hạng lại chunks | reranker |
| Đổi mapping lớn | reindex |
| Deploy an toàn index mới | alias |

---

# 50. Kết luận

Elasticsearch không khó nếu học đúng thứ tự.

Bạn chỉ cần nhớ:

```text
1. Index giống table
2. Document giống row JSON
3. Mapping giống schema
4. text để search, keyword để filter/sort/group
5. Analyzer biến text thành token
6. Inverted index giúp search nhanh
7. Bool query là query quan trọng nhất
8. Aggregation giống GROUP BY
9. Bulk dùng cho data lớn
10. RAG cần dense_vector + metadata filter + hybrid search
```

Nếu đang làm RAG, bạn không cần học toàn bộ Elasticsearch ngay.  
Hãy tập trung vào:

```text
mapping
bulk
match / bool / filter
knn vector search
hybrid search
RRF
reindex alias
```

Đó là phần có giá trị thực tế nhất.
