׳׳׳

input {
    rethinkdb {
        host => "10.71.34.101"
        port => 28015
        auth_key => ""
        watch_dbs => ["table_name"]
        watch_tables => ["table_name.countries"]
        backfill => true
    }
}

filter{
  if ![new_val] and [old_val] {
    mutate {
        add_field => {
          "[@metadata][action]" => "delete"
          "[@metadata][id]" => "%{[old_val][id]}"
          "[@metadata][index]" => "%{[db]}"
          "[@metadata][document_type]" => "%{[table]}"
        }
    }
  }
  if [new_val] and [old_val] {
    ruby  {
        init => "require 'json'"
        code => "
            e = event['new_val']
            e.each_with_index do |(key, value), index|
                event[key] = value
            end
        "
    }
    mutate {
      add_field => {
         "[@metadata][action]" => "update"
         "[@metadata][id]"     => "%{[new_val][id]}"
         "[@metadata][index]" => "%{[db]}"
         "[@metadata][document_type]" => "%{[table]}"
      }
      remove_field => [ "old_val", "new_val" ]
    }
  }
  if [new_val] and ![old_val] {
    ruby  {
        init => "require 'json'"
        code => "
            e = event['new_val']
            e.each_with_index do |(key, value), index|
                event[key] = value
            end
        "
    }
    mutate {
      add_field => {
        "[@metadata][action]" => "index"
        "[@metadata][id]"     => "%{[new_val][id]}"
        "[@metadata][index]" => "%{[db]}"
        "[@metadata][document_type]" => "%{[table]}"
      }
      remove_field => [ "old_val", "new_val" ]
    }
  }

}

output {
    elasticsearch {
        hosts => ["192.168.0.101:9200"]
        action => "%{[@metadata][action]}"
        document_id => "%{[@metadata][id]}"
        index => "%{[@metadata][index]}"
        document_type => "%{[@metadata][document_type]}"
    }
    stdout {
        codec => json_lines
    }
}

׳׳׳