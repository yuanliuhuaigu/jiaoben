var enable = true;

// Provider Base
var ruleProviderBase = {
  interval: 0,
  type: 'http'
};

var ruleProviderCommonClassical = { ...ruleProviderBase, behavior: 'classical' };
var ruleProviderCommonDomain = { ...ruleProviderBase, behavior: 'domain' };
var ruleProviderCommonIpcidr = { ...ruleProviderBase, behavior: 'ipcidr' };
var ruleProviderFormatText = { format: 'text' };

// Rule Providers
var ruleProviders = {
  acl_lan: { ...ruleProviderCommonClassical, ...ruleProviderFormatText, url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/LocalAreaNetwork.list', path: './ruleset/acl_lan.list' },
  acl_unban: { ...ruleProviderCommonClassical, ...ruleProviderFormatText, url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/UnBan.list', path: './ruleset/acl_unban.list' },
  acl_ad: { ...ruleProviderCommonClassical, ...ruleProviderFormatText, url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/BanAD.list', path: './ruleset/acl_ad.list' },
  acl_ad_app: { ...ruleProviderCommonClassical, ...ruleProviderFormatText, url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/BanProgramAD.list', path: './ruleset/acl_ad_app.list' },
  acl_google_cn: { ...ruleProviderCommonClassical, ...ruleProviderFormatText, url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/GoogleCN.list', path: './ruleset/acl_google_cn.list' },
  acl_telegram: { ...ruleProviderCommonClassical, ...ruleProviderFormatText, url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/Telegram.list', path: './ruleset/acl_telegram.list' },
  acl_youtube: { ...ruleProviderCommonClassical, ...ruleProviderFormatText, url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/Ruleset/YouTube.list', path: './ruleset/acl_youtube.list' },
  acl_bahamut: { ...ruleProviderCommonClassical, ...ruleProviderFormatText, url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/Ruleset/Bahamut.list', path: './ruleset/acl_bahamut.list' },
  acl_bilibili: { ...ruleProviderCommonClassical, ...ruleProviderFormatText, url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/Ruleset/Bilibili.list', path: './ruleset/acl_bilibili.list' },
  acl_bilibili_hmt: { ...ruleProviderCommonClassical, ...ruleProviderFormatText, url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/Ruleset/BilibiliHMT.list', path: './ruleset/acl_bilibili_hmt.list' },
  acl_proxy: { ...ruleProviderCommonClassical, ...ruleProviderFormatText, url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/ProxyGFWlist.list', path: './ruleset/acl_proxy.list' },
  acl_cn_ip: { ...ruleProviderCommonIpcidr, ...ruleProviderFormatText, url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/ChinaIp.list', path: './ruleset/acl_cn_ip.list' },
  acl_cn_domain: { ...ruleProviderCommonDomain, ...ruleProviderFormatText, url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/ChinaDomain.list', path: './ruleset/acl_cn_domain.list' },
  acl_cn_company: {
    ...ruleProviderCommonIpcidr,
    ...ruleProviderFormatText,
    url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/ChinaCompanyIp.list',
    path: './ruleset/acl_cn_company.list'
  },
  acl_download: { ...ruleProviderCommonClassical, ...ruleProviderFormatText, url: 'https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/Download.list', path: './ruleset/acl_download.list' }
};

const RE = {
  clean: /剩余|流量|到期|订阅|官网|客服|套餐|余额|traffic|expire|subscription|plan|quota|support|official/i,
  emoji: /[\uD83C][\uDDE6-\uDDFF]/,
  cn: /🇨🇳/g,

  hk: /(港|HK|Hong Kong)/i,
  jp: /(日本|JP|Japan|东京|大阪)/i,
  us: /(美|US|United States)/i,
  sg: /(新加坡|SG|Singapore)/i,
  tw: /(台|TW|Taiwan)/i,

  hk2: /(🇭🇰|港|HK|Hong Kong)/i,
  jp2: /(🇯🇵|日本|JP|Japan)/i,
  us2: /(🇺🇲|美|US|United States)/i,
  sg2: /(🇸🇬|新加坡|SG|Singapore)/i,
  tw2: /(🇹🇼|台|TW|Taiwan)/i
};

function main(config) {
  if (!enable) return config;

  config['find-process-mode'] = 'always';

  let proxies = config.proxies || [];
  let cleaned = [];

  for (let p of proxies) {
    if (RE.clean.test(p.name)) continue;

    let name = p.name;

    name = name.replace(RE.cn, '🇹🇼');

    if (!RE.emoji.test(name)) {
      if (RE.hk.test(name)) name = '🇭🇰 ' + name;
      else if (RE.jp.test(name)) name = '🇯🇵 ' + name;
      else if (RE.us.test(name)) name = '🇺🇲 ' + name;
      else if (RE.sg.test(name)) name = '🇸🇬 ' + name;
      else if (RE.tw.test(name)) name = '🇹🇼 ' + name;
    }

    p.name = name;
    cleaned.push(p);
  }

  config.proxies = cleaned;

  const getProxies = (re) => {
    const res = cleaned.filter(p => re.test(p.name)).map(p => p.name);
    return res.length ? res : ['DIRECT'];
  };

  const allNames = cleaned.map(p => p.name);
  const safeAll = allNames.length ? allNames : ['DIRECT'];

  config['proxy-groups'] = [
    { name: '🗺 节点选择', type: 'select', proxies: ['🇭🇰 香港节点','🇹🇼 台湾节点','🇸🇬 狮城节点','🇯🇵 日本节点','🇺🇲 美国节点','⛩️ 手动切换'] },
    { name: '⛩️ 手动切换', type: 'select', proxies: safeAll },
    { name: '📲 电报消息', type: 'select', proxies: ['🗺 节点选择','🇸🇬 狮城节点','🇭🇰 香港节点','🇹🇼 台湾节点','🇯🇵 日本节点','🇺🇲 美国节点','⛩️ 手动切换'] },
    { name: '🍻 哔哩哔哩', type: 'select', proxies: ['🧭 全球直连','🇹🇼 台湾节点','🇭🇰 香港节点','⛩️ 手动切换'] },
    { name: '🍺 巴哈姆特', type: 'select', proxies: ['🇹🇼 台湾节点','🗺 节点选择','⛩️ 手动切换'] },
    { name: '🎬 油管视频', type: 'select', proxies: ['🗺 节点选择','🇸🇬 狮城节点','🇭🇰 香港节点','🇹🇼 台湾节点','🇯🇵 日本节点','🇺🇲 美国节点','⛩️ 手动切换'] },
    { name: '🌸 应用净化', type: 'select', proxies: ['REJECT','DIRECT'] },
    { name: '🌿 广告拦截', type: 'select', proxies: ['REJECT','DIRECT'] },
    { name: '🐟 漏网之鱼', type: 'select', proxies: ['🗺 节点选择','DIRECT','🇭🇰 香港节点','🇹🇼 台湾节点','🇸🇬 狮城节点','🇯🇵 日本节点','🇺🇲 美国节点','⛩️ 手动切换'] },
    { name: '🧭 全球直连', type: 'select', proxies: ['DIRECT','🗺 节点选择'] },

    { name: '🇭🇰 香港节点', type: 'select', proxies: getProxies(RE.hk2) },
    { name: '🇯🇵 日本节点', type: 'select', proxies: getProxies(RE.jp2) },
    { name: '🇺🇲 美国节点', type: 'select', proxies: getProxies(RE.us2) },
    { name: '🇸🇬 狮城节点', type: 'select', proxies: getProxies(RE.sg2) },
    { name: '🇹🇼 台湾节点', type: 'select', proxies: getProxies(RE.tw2) }
  ];

  const baseRules = [
    'RULE-SET,acl_lan,🧭 全球直连',
    'RULE-SET,acl_unban,🧭 全球直连',
    'RULE-SET,acl_google_cn,🧭 全球直连',
    'RULE-SET,acl_ad,🌿 广告拦截',
    'RULE-SET,acl_ad_app,🌸 应用净化',
    'RULE-SET,acl_telegram,📲 电报消息',
    'RULE-SET,acl_youtube,🎬 油管视频',
    'RULE-SET,acl_bahamut,🍺 巴哈姆特',
    'RULE-SET,acl_bilibili,🍻 哔哩哔哩',
    'RULE-SET,acl_bilibili_hmt,🍻 哔哩哔哩',
    'RULE-SET,acl_proxy,🗺 节点选择',
    'RULE-SET,acl_cn_ip,🧭 全球直连,no-resolve',
    'RULE-SET,acl_cn_domain,🧭 全球直连',
    'RULE-SET,acl_cn_company,🧭 全球直连',
    'RULE-SET,acl_download,🧭 全球直连',
    'GEOIP,CN,🧭 全球直连',
    'MATCH,🐟 漏网之鱼'
  ];

  const blockRules = [
    'com.oplus.safecenter',
    'com.oplus.safecenter:stealth',
    'com.oplus.safecenter:seedling',
    'com.oplus.safecenter:ui',
    'com.oplus.athena',
    'com.nearme.statistics.rom',
    'com.coloros.safecenter'
  ].map(p => `PROCESS-NAME,${p},REJECT`);

  const mangaRule = config.mode !== 'Global'
    ? ['PROCESS-NAME,com.copymanga.app,🇸🇬 狮城节点']
    : [];

  config.rules = blockRules.concat(mangaRule, baseRules);
  config['rule-providers'] = ruleProviders;

  return config;
}
