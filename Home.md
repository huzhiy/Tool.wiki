/**
     * 经纬度转换；度分秒转数值
     * 逻辑：
     * 1、秒/60
     * 2、（分+(秒/60)）/60
     * 3、度+（分+(秒/60)）/60
     * @param der  度
     * @param min  分
     * @param sec  秒
     * @return
     */
    public static String dataConver(Double der,Double min,Double sec){
        Double s=sec/60;
        Double m=(min+s)/60;
        der=der+m;
        return df.format(der);
    }