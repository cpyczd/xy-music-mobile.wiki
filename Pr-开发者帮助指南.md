> 最后一次更新时间2021-07-21

### 项目组织划分
```
.
├── application.dart  # 应用全局初始化的地方
├── common # 公共包
├── config # 配置类包
├── dao # 数据库操作的Dao层服务
├── model # 各种实体类
├── pages # 页面层
├── router # 路由配置层
├── service # 服务层
├── util # 工具类
└── view_widget # 一些公共的组件Widget
```

### 1. 添加其他音乐播放源
#### 1. 创建歌曲解析类

在``service`` - ``music``文件下创建自定义第三方解析类此类需要继承 ``BaseMusicService`` 并实现里面的方法。

**示例代码：**

````dart
class MgMusicServiceImplBak extends BaseMusicService {
  @override
  Future<String> getLyric(MusicEntity entity) async {
    String lrcUrl = entity.originData["lyricUrl"];
    String lrc = await util.HttpUtil.get(lrcUrl, serializationJson: false);
    entity.lrc = lrc;
    return lrc;
  }

  @override
  Future<String> getPic(MusicEntity entity) {
    return Future.value(entity.picImage);
  }

  @override
  Future<List<MusicEntity>> searchMusic(String keyword,
      {int size = 10, int current = 0}) async {
    //Todo Network  Request
    return [];
  }

  @override
  MusicEntity setQuality(MusicEntity entity, Map map) {
    //Todo 从设置里获取音频设置
    return entity;
  }

  @override
  Future<List<String>> getHotSearch() {
    throw UnimplementedError();
  }

  @override
  MusicSourceConstant? supportSource({Object? fliter}) {
    return MusicSourceConstant.mg;
  }

  @override
  List<Lyric> formatLyric(String lyricStr) {
    return defaultFormatLyric(lyricStr);
  }
	
  //返回支持的解析源列表 可定义多个
  @override 
  List<BaseParseMusicPlayUrl> getParseRouters() {
    return [_AlphaMusicParse()];
  }
}

//定义歌曲播放解析路线 继承BaseParseMusicPlayUrl类实现里面的方法
class _AlphaMusicParse extends BaseParseMusicPlayUrl {
  @override
  PlayUrlParseRoutesEnum getParseRoute() {
    return PlayUrlParseRoutesEnum.ALPHA;  //返回所支持的路线定义
  }
	
  
  //解析并返回 音乐播放文件url  xxx.mp3等这种格式
  @override
  Future<String> parsePlayUrl(MusicEntity entity) async {
    Map result = await util.HttpUtil.post("https://music.sonimei.cn/",
        data: {"input": entity.hash, "type": "migu", "filter": "id", "page": 1},
        options: Options(headers: {
          "x-requested-with": "XMLHttpRequest",
          "Content-Type": "multipart/form-data"
        }));
    if (result["code"] != 200) {
      return Future.error("解析失败");
    }
    entity.playUrl = result["data"][0]["url"];
    return entity.playUrl!;
  }
}
````



在实现的方法里：``MusicSourceConstant`` 是返回支持的解析源 具体可参考查看类定义，如果您新加解析源可手动添加一个新的解析源枚举常量，并定义好对应的中文名称。

````dart
///播放源
enum MusicSourceConstant { kg, kw, tx, wy, mg, xm, none }

extension MusicSourceExtension on MusicSourceConstant {
  String get name => describeEnum(this);

  String get desc => originalDesc;

  String get aliasDesc {
    switch (this) {
      case MusicSourceConstant.kg:
        return '小枸音乐';
      case MusicSourceConstant.kw:
        return '小蜗音乐';
      case MusicSourceConstant.tx:
        return '小秋音乐';
      case MusicSourceConstant.wy:
        return '小芸音乐';
      case MusicSourceConstant.mg:
        return '小密音乐';
      case MusicSourceConstant.xm:
        return '小夏音乐';
      default:
        return 'None';
    }
  }

  String get originalDesc {
    switch (this) {
      case MusicSourceConstant.kg:
        return '酷狗';
      case MusicSourceConstant.kw:
        return '酷我';
      case MusicSourceConstant.tx:
        return 'QQ';
      case MusicSourceConstant.wy:
        return '网易';
      case MusicSourceConstant.mg:
        return '咪咕';
      case MusicSourceConstant.xm:
        return '虾米';
      default:
        return 'None';
    }
  }
}
````



在您定义歌曲播放解析路线可定义多个解析线路解析类，每一个解析线路解析类都需要实现``BaseParseMusicPlayUrl`` 此抽象类定义的方法。之后在``getParseRouters()`` 方法里返回此数组的定义。

其他具体请参考本项目中已有的歌曲解析类的实现逻辑。

自定义解析线路类请在同一个文件里定义class并设置私有类。



#### 2. 注册到容器服务里

当您的解析服务类写好后请先进行Tast类的测试确定无误后在进行下面的操作。

当您测试完成无误后需要把您的服务托管到容器服务里进行注册，``lib/service/service_register.dart`` 在此dart文件里注册方法里注册实例化您的解析服务。

````dart
///音乐服务
void _registerMusicService() {
  ///注册酷狗服务
  musicServiceProviderMange.register(KGMusicServiceImpl());

  ///咪咕服务
  musicServiceProviderMange.register(MgMusicServiceImpl());
		
  //Todo 添加一项
  musicServiceProviderMange.register(xxxx()  您的类的实例化);
}
````

注册到这里的服务，在运行项目的时候就能够被支持，在搜索歌曲时就能使用您的解析服务了。



#### 3. 容器服务的使用

容器服务是简单的统一依赖管理服务。

被注册进去的服务能够根据条件快速的找到所支持的播放源，和能够快速的查询出来支持的播放源，方便快捷管理各个播放源解析类的调用解析。

**源码的定义：**

````dart

class BaseServiceProviderManage<T extends BaseCommon> {
  final List<T> _providers = [];

  ///注册提供者
  void register(T service) {
    _providers.add(service);
  }

  ///返回支持的提供者
  List<T> getSupportProvider(MusicSourceConstant source, {Object? fliter}) {
    return _providers
        .where((element) => element.support(source, fliter: fliter))
        .toList();
  }

  ///返回所支持的源
  List<MusicSourceConstant?> getSupportSourceList() {
    return _providers.map((e) => e.supportSource()).toList();
  }

  List<T> getSupportProviderAll(List<MusicSourceConstant> sources,
      {Object? fliter}) {
    return Stream.fromIterable(
            sources.map((e) => getSupportProvider(e)).toList())
        .flatMap((value) => Stream.fromIterable(value))
        .toList() as List<T>;
  }

  List<T> getProviderAll() {
    return List.from(_providers);
  }
}

///音乐解析管理
final musicServiceProviderMange = BaseServiceProviderManage<BaseMusicService>();

///歌单管理
final squareServiceProviderMange =
    BaseServiceProviderManage<BaseSongSquareService>();

///排行榜服务管理
final songRankingServiceProviderMange =
    BaseServiceProviderManage<BaseSongRankingService>();
````



**使用示例：**

````dart
var service =
        musicServiceProviderMange.getSupportProvider(entity.source).first;
    try {
      await service.getPlayUrl(entity);
      //播放URL加载成功后保存到数据库
      _playListModel!.save();
    } catch (e) {
      logger.e("PlayerService => 音乐解析失败");
      ToastUtil.show(msg: "播放${entity.songName}失败");
      //直接进行播放下一首
      _playCompletedHandler();
      return Future.error(e);
    }
````