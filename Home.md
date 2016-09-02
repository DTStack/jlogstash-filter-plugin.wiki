#DateISO8601:
   match:必填 map结构（{"timestamp":{"srcFormat":"dd/MMM/yyyy:HH:mm:ss Z","target":"timestamp","locale":"en"}}）

#Remove:
  fields:必填 list结构

#IpIp：
  source: 默认值 clientip 需要解析的ip

  target: 默认值 ipip 

  size: 默认值 5000

#UA:
  source:必填 需要解析属性
   