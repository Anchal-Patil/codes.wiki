 #include <stdio.h>
 #include <stdlib.h>

  #define SIZE 10

  struct HashNode {
     int key;
     int value;
  };

  struct HashTable {
     struct HashNode* table[SIZE];
  };

  int hash_function(int key) {
     return key % SIZE;
  }

    int quadratic_probe(int key, int i) {
    return (hash_function(key) + i * i) % SIZE;
 }

   struct HashNode* create_node(int key, int value) {
        struct HashNode* node = (struct HashNode*)malloc(sizeof(struct HashNode));
          node->key = key;
          node->value = value;
     return node;
  }

     struct HashTable* create_table() {
     struct HashTable* hash_table = (struct HashTable*)malloc(sizeof(struct HashTable));
       for (int i = 0; i < SIZE; i++) {
        hash_table->table[i] = NULL;
    }
     return hash_table;
}

         void insert(struct HashTable* hash_table, int key, int value) {
          int index = hash_function(key);
        int i = 1;
         while (hash_table->table[index] != NULL) {
        index = quadratic_probe(key, i);
        i++;
         }
        hash_table->table[index] = create_node(key, value);
}

         int search(struct HashTable* hash_table, int key) {
            int index = hash_function(key);
            int i = 1;
           while (hash_table->table[index] != NULL) {
          if (hash_table->table[index]->key == key) {
            return hash_table->table[index]->value;
      }
          index = quadratic_probe(key, i);
          i++;
    }
           return -1; // Key not found
     }

        int delete(struct HashTable* hash_table, int key) {
          int index = hash_function(key);
         int i = 1;
         while (hash_table->table[index] != NULL) {
           if (hash_table->table[index]->key == key) {
            free(hash_table->table[index]);
            hash_table->table[index] = NULL;
            return 1; // Key deleted successfully
        }
            index = quadratic_probe(key, i);
             i++;
    }
    return 0; // Key not found
     }

        void print_table(struct HashTable* hash_table) {
        for (int i = 0; i < SIZE; i++) {
           if (hash_table->table[i] != NULL) {
            printf("Index %d: Key %d, Value %d\n", i, hash_table->table[i]->key, hash_table->table[i]->value);
        }
    }
}

      int main()

 {
        
    struct HashTable* hash_table = create_table();

       insert(hash_table, 5, 50);
          insert(hash_table, 15, 150);
        insert(hash_table, 25, 250);

        printf("Search result for key 15: %d\n", search(hash_table, 15));
        printf("Search result for key 10: %d\n", search(hash_table, 10));

        delete(hash_table, 15);
         printf("After deleting key 15:\n");
      print_table(hash_table);

      return 0;
   }
