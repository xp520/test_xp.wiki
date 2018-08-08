PeerNetwork概述

---------CPeer----------------------------------
源文件  		类
peer.h,peer.cpp		CPeer
简述
peer为p2p的基本类

主要变量及函数
主要变量
类	变量名称	类型		描述
CPeer 	 nNonce		uint64 		创建的时候生成的随机数peernet中唯一标识
	pClient		CIOClient*	基础通讯对象
	pPeerNet	CPeerNet *	p2p网络对象
主要函数
函数名				描述
void CPeer::Activate() 		初始化
void CPeer::Read(size_t nLength,CompltFunc fnComplt) 读取消息，并回调（子类mvpeer中调用）


----------CMvPeer-----------------------------------

源文件  		类		父类
mvpeer.h,mvpeer.cpp	CMvPeer 	CPeer
简述


主要变量及函数
主要变量
类	变量名称	类型		描述


主要函数
函数名				描述


整理者	日期
xp	2018.08.08



--template-----
源文件  		类		父类
aaa.h,aaa.cpp		aaa 	
简述


主要变量及函数
主要变量
类	变量名称	类型		描述


主要函数
函数名				描述
